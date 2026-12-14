# Code examples

Each example uploads `face.jpg` and prints the HTTP status and JSON body. Run them on the host with [`FL_API_KEY`](auth.md) set.

| Language | Requirements |
|---|---|
| cURL | cURL |
| Python | Python 3 with Requests |
| JavaScript | Node.js 22+ in an `.mjs` file |
| Java | Java 17 with Spring Web 6.1 and its dependencies |
| C# | .NET 8 |
| PHP | PHP 8 with the cURL extension |

=== "cURL"

    ```bash
    curl -sS -H "X-API-Key: $FL_API_KEY" \
      -F 'file=@face.jpg' http://127.0.0.1:18081/verify_liveness
    ```

=== "Python"

    ```python
    import os
    import requests

    with open("face.jpg", "rb") as photo:
        response = requests.post(
            "http://127.0.0.1:18081/verify_liveness",
            headers={"X-API-Key": os.environ["FL_API_KEY"]},
            files={"file": ("face.jpg", photo, "image/jpeg")},
            timeout=30,
        )
    print(response.status_code, response.text)
    ```

=== "JavaScript"

    ```javascript
    import { readFile } from "node:fs/promises";

    const form = new FormData();
    const photo = await readFile("face.jpg");
    form.append("file", new Blob([photo], {type: "image/jpeg"}), "face.jpg");
    const response = await fetch("http://127.0.0.1:18081/verify_liveness", {
      method: "POST",
      headers: {"X-API-Key": process.env.FL_API_KEY},
      body: form,
      signal: AbortSignal.timeout(30000)
    });
    console.log(response.status, await response.text());
    ```

=== "Java"

    ```java
    import java.io.File;
    import java.net.URI;
    import org.springframework.core.io.FileSystemResource;
    import org.springframework.http.MediaType;
    import org.springframework.util.LinkedMultiValueMap;
    import org.springframework.web.client.RestClient;

    class Verify {
        public static void main(String[] args) {
            var form = new LinkedMultiValueMap<String, Object>();
            form.add("file", new FileSystemResource(new File("face.jpg")));
            RestClient.create().post()
                .uri(URI.create("http://127.0.0.1:18081/verify_liveness"))
                .header("X-API-Key", System.getenv("FL_API_KEY"))
                .contentType(MediaType.MULTIPART_FORM_DATA)
                .body(form)
                .exchange((request, response) -> {
                    System.out.println(response.getStatusCode());
                    response.getBody().transferTo(System.out);
                    return null;
                });
        }
    }
    ```

=== "C#"

    ```csharp
    using System;
    using System.IO;
    using System.Net.Http;

    using var client = new HttpClient();
    client.DefaultRequestHeaders.Add("X-API-Key",
        Environment.GetEnvironmentVariable("FL_API_KEY"));
    using var form = new MultipartFormDataContent();
    form.Add(new StreamContent(File.OpenRead("face.jpg")), "file", "face.jpg");
    using var response = await client.PostAsync(
        "http://127.0.0.1:18081/verify_liveness", form);
    Console.WriteLine(response.StatusCode);
    Console.WriteLine(await response.Content.ReadAsStringAsync());
    ```

=== "PHP"

    ```php
    <?php
    $ch = curl_init('http://127.0.0.1:18081/verify_liveness');
    curl_setopt_array($ch, [
        CURLOPT_HTTPHEADER => ['X-API-Key: ' . getenv('FL_API_KEY')],
        CURLOPT_POSTFIELDS => ['file' => new CURLFile('face.jpg', 'image/jpeg', 'face.jpg')],
        CURLOPT_RETURNTRANSFER => true,
        CURLOPT_TIMEOUT => 30
    ]);
    $body = curl_exec($ch);
    if ($body === false) {
        throw new RuntimeException(curl_error($ch));
    }
    echo curl_getinfo($ch, CURLINFO_HTTP_CODE), PHP_EOL, $body;
    ```

!!! tip "From sample to production"
    These samples print responses for local testing. In your application, [handle the decision](results.md), set a request timeout and keep personal data out of logs.
