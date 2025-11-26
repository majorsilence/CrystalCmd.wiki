
## Overview

The server exposes a polled report generation endpoint at {serverUrl}/export/poll with two steps:
1.POST /export/poll — upload the request (report template + data). Server responds with an upload id (body = id) and HTTP 200 on success.
2.GET /export/poll — poll using the upload id (sent in the id request header). Server returns:
- 202 Accepted while the report is still processing
- 200 OK with the generated report stream (binary PDF) when complete
- non-2xx for errors (response body contains an error message)

Key request/response details
- POST /export/poll
- Method: POST
- URI: ${serverUrl.TrimEnd('/')}/export/poll
- Body: JSON (the client serializes an object containing ReportData and Template).
- The client sends the JSON gzipped and sets:
  - Content-Type: application/json
  - Content-Encoding: gzip
  - Accept: application/json
- Authorization: either Authorization: Bearer <token> or Authorization: Basic <base64(user:pass)>
- Response: body contains the upload id (string). Status 200 on success.
- GET /export/poll
  - Method: GET
  - URI: ${serverUrl.TrimEnd('/')}/export/poll
  - Headers:
    - id: <upload-id> (required)
    - Same Authorization form as POST
    - User-Agent should be set (client sets a specific User-Agent)
  - Server behavior:
    - When still working: returns 202 Accepted
    - When finished: returns 200 OK and the response body is the generated report (binary). Client should read the raw response stream.
  - Client implementation notes (from the C# client):
    - Poll interval: 1 second
    - Poll timeout: 600 seconds (10 minutes)

## C# example

```cs
DataTable dt = new DataTable();

// init reprt data
var reportData = new Majorsilence.CrystalCmd.Common.Data()
{
    DataTables = new Dictionary<string, string>(),
    MoveObjectPosition = new List<Majorsilence.CrystalCmd.Common.MoveObjects>(),
    Parameters = new Dictionary<string, object>(),
    SubReportDataTables = new List<Majorsilence.CrystalCmd.Common.SubReports>()
};

// add as many data tables as needed.  The client library will do the necessary conversions to json/csv.
reportData.AddData("report name goes here", "table name goes here", dt);

// export to pdf
var crystalReport = System.IO.File.ReadAllBytes("The rpt template file path goes here");
using (var instream = new MemoryStream(crystalReport))
using (var outstream = new MemoryStream())
{
    var rpt = new Majorsilence.CrystalCmd.Client.ReportWithPolling(serverUrl, username: "The server username goes here", password: "The server password goes here");
    using (var stream = await rpt.GenerateAsync(reportData, instream, _httpClient))
    {
        stream.CopyTo(outstream);
        return outstream.ToArray();
    }
}
```

## Bash / curl example
This example shows:
create the JSON payload (the Template field is the base64 encoding of the report template file — .NET/Json will deserialize base64 into byte[]),
gzip it,
POST to get an upload id,
poll until success and save the resulting binary to report.pdf.

```bash
# Variables
SERVER="https://c.majorsilence.com"
TEMPLATE_FILE="thereport.rpt"
PAYLOAD_JSON="payload.json"
PAYLOAD_GZ="payload.json.gz"
TOKEN="your_bearer_token"   # or leave empty to use Basic auth
USER_AGENT="Majorsilence.CrystalCmd.Client/1.0.0"
OUT_FILE="report.pdf"

# Prepare JSON payload: ReportData as {} and Template as base64 of the template file
# GNU base64: -w0 to avoid line wraps. On macOS use: base64 -b 0
cat > "${PAYLOAD_JSON}" <<EOF
{
  "ReportData": {},
  "Template": "$(base64 -w0 "${TEMPLATE_FILE}")"
}
EOF

# Gzip the JSON (send compressed)
gzip -c "${PAYLOAD_JSON}" > "${PAYLOAD_GZ}"

# POST the gzipped JSON to /poll. The response body is the upload id (plain text).
UPLOAD_ID=$(curl -s \
  -H "User-Agent: ${USER_AGENT}" \
  -H "Content-Type: application/json" \
  -H "Content-Encoding: gzip" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer ${TOKEN}" \
  --data-binary @"${PAYLOAD_GZ}" \
  "${SERVER}/export/poll")

echo "Upload id: ${UPLOAD_ID}"

# Poll loop: request GET /poll with header id: <upload-id>
# Save response body to a temp file, read HTTP status code
while true; do
  HTTP_STATUS=$(curl -s -w "%{http_code}" -o "${OUT_FILE}.tmp" \
    -H "User-Agent: ${USER_AGENT}" \
    -H "id: ${UPLOAD_ID}" \
    -H "Authorization: Bearer ${TOKEN}" \
    "${SERVER}/export/poll")

  if [ "${HTTP_STATUS}" = "202" ]; then
    # still processing
    sleep 1
    continue
  elif [ "${HTTP_STATUS}" = "200" ]; then
    # success — move temp file to final file
    mv "${OUT_FILE}.tmp" "${OUT_FILE}"
    echo "Report ready: ${OUT_FILE}"
    break
  else
    # error — print body (text) and exit
    echo "Error from server (HTTP ${HTTP_STATUS}):"
    cat "${OUT_FILE}.tmp"
    rm -f "${OUT_FILE}.tmp"
    exit 1
  fi
done
```

## Notes and tips
- Ensure the server URL ends without a trailing slash (client code trims it).
- Use the same Authorization method for both POST and GET.
- The .NET client sets a User-Agent header; some servers require it — include one.
- Adjust polling timeout and interval to match your server SLAs (the sample client uses 1s interval and 600s timeout).
