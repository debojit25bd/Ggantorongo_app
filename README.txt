এই ফাইলগুলো গোপন রাখুন, কাউকে দেবেন না, GitHub রিপোতে আপলোড করবেন না।
key.pem, cert.pem : APK বানাতে (python3 tools/build_apk.py key.pem cert.pem out.apk)
upload.p12 : Play Store আপলোড কী (alias: upload)
KEYSTORE_PASSWORD.txt : upload.p12-এর পাসওয়ার্ড (GitHub secret: KEYSTORE_PASSWORD)
KEYSTORE_BASE64.txt : GitHub secret KEYSTORE_BASE64-এর মান
