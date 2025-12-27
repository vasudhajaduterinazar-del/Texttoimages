<?php
header("Content-Type: application/json");

// Debug mode (sirf testing ke liye)
// ini_set('display_errors', 1); 
// error_reporting(E_ALL);

$input = json_decode(file_get_contents("php://input"), true);
$prompt = trim($input['prompt'] ?? '');

if (!$prompt) {
    echo json_encode(["error" => "No prompt provided"]);
    exit;
}

/* ===== YOUR API KEY ===== */
$API_KEY = "1524|BpmrCOOIPDQ0Q91ZWTY4Jv0VEoSPL9KpxhHmGz6280d81fbb"; // 👈 yahan apni DEAPI key paste karo
$API_URL = "https://api.deapi.ai/v1/text-to-image"; // ✅ Latest DEAPI endpoint

/* ===== Request Payload ===== */
$postData = [
    "prompt" => $prompt,
    "size" => "512x512",
    "model" => "sdxl",
    "steps" => 30
];

/* ===== CURL ===== */
$ch = curl_init($API_URL);
curl_setopt_array($ch, [
    CURLOPT_RETURNTRANSFER => true,
    CURLOPT_POST => true,
    CURLOPT_HTTPHEADER => [
        "Authorization: Bearer $API_KEY",
        "Content-Type: application/json"
    ],
    CURLOPT_POSTFIELDS => json_encode($postData),
    CURLOPT_TIMEOUT => 90, // long timeout
]);

$response = curl_exec($ch);
$httpCode = curl_getinfo($ch, CURLINFO_HTTP_CODE);
$curlError = curl_error($ch);
curl_close($ch);

/* ===== Error Handling ===== */
if ($curlError) {
    echo json_encode(["error" => "CURL Error: $curlError"]);
    exit;
}

if ($httpCode != 200) {
    echo json_encode(["error" => "API HTTP Error: $httpCode"]);
    exit;
}

$result = json_decode($response, true);

// DEAPI returns image in base64 string under data -> image
if (!isset($result['data']['image']) || empty($result['data']['image'])) {
    echo json_encode(["error" => "API returned empty image"]);
    exit;
}

/* ===== SUCCESS ===== */
echo json_encode([
    "image" => $result['data']['image']
]);
