NIGHTFALL / Lily: priorities and current position
First, we're putting offline voice recognition on pause. No more microphone tests, no more Whisper tuning, and no replacement of the working setup. The current checkpoint is:
- Phone: Redmi 15 4G, Android 15, Snapdragon 685, approximately 7.46 GiB usable system RAM.
- Working local brain: Qwen2 0.5B Q4_K_M on the phone through llama.cpp, serving on port 8080. Its baseline was approximately 21 tokens/second in the test we recorded.
- Voice experiment: whisper.cpp built successfully, the small model was verified, and a real microphone recording was transcribed. The 11-second bundled sample took about 27 seconds, and peak Whisper process memory was about 746 MB. We did not finish measuring real-microphone accuracy.
- Important: the existing Qwen server and its configuration stay untouched while we plan the upgrade.
I can use this checkpoint as our reference in this conversation. I cannot manually guarantee that it has been written to your account's persistent Memory from here, so I won't pretend I have saved it permanently.
1. The priorities, in order
1. Upgrade the local brain
   
   Download a suitable Qwen3 1.7B GGUF as a separate model file. Verify it, run it independently, and compare quality, speed, and memory against the existing Qwen2 0.5B. Keep the old model as the rollback option.
2. Build the connection layer
   
   Make the same local AI service reachable through the same Wi-Fi router, a phone hotspot, and USB tethering. Then design a separate remote-access path for connections from outside the home network.
3. Finish the universal API controller
   
   Verify provider adapters, model selection, credentials, per-agent routing, fallback behaviour, errors, and live requests. A passing mock test is not the same as a successful real API call.
4. Connect real providers
   
   Start with one provider, validate it end-to-end, then add others. Keep the local brain available as the offline fallback.
5. Add security and reliability
   
   Protect API keys, avoid exposing unauthenticated local services, add connection health checks, and make remote access private rather than opening random ports.
6. Return to offline voice later
   
   Only after the model and network/API foundations are stable.
2. Is the universal API controller already built?
The foundation is built. The full provider system is not yet confirmed complete.

I checked the saved project reports and the December project file listing. The backend contains:
Capability	Evidence in the project
Provider router	Present
Per-agent provider choices and fallback policies	Implemented
Local provider	Implemented
OpenAI adapter	Implemented, live call untested
Anthropic adapter	Implemented, live call untested
Gemini adapter	Present, but deliberately held
Secure credential storage	Implemented in the backend design, but real Windows DPAPI persistence not verified
Nine additional catalogue providers	Not implemented in the integration report
The backend report says the router was tested with mocks and loopback requests, not real cloud API calls. The integration report also says the project has 310 focused backend/integration tests passing and 25 skipped, but that does not prove a real provider request works. 
BACKEND_CHANGE_REPORT.md
 BUILD_REPORT.md
 INSTALL-WIN7.md

So I can confirm that the multi-provider architecture exists. I cannot honestly confirm that the universal API controller is finished and production-ready. The next milestone is one successful real provider request, followed by testing fallback and key handling.
3. Free API keys and provider eligibility
There is an important snag here: several providers that advertise free developer access currently require the account holder to be at least 18.
Provider	Free access information	Important eligibility point
Google Gemini API	Has a free tier for eligible developers	API terms require users to be 18+ and prohibit API clients likely to be accessed by under-18s. In the EEA, UK and Switzerland, API clients must use paid services.  Google AI Studio+1
Groq	Has a free developer tier with rate limits	Its Cloud Services agreement requires users to be 18+.  GroqDocs+1
OpenRouter	Offers free model endpoints with strict daily limits	Its terms require users to be 18+.  OpenRouter+1
Mistral	Has a free evaluation mode	Its current documentation says Free mode does not include API usage.  Mistral Help Center+1
Hugging Face Inference Providers	Free users currently have no included monthly inference credits	Hugging Face accounts start at age 13, but inference still requires purchased credits or an eligible paid plan.  Hugging Face+1
GitHub Models	Not an option anymore	The service was retired on July 30, 2026.  GitHub Changelog+1
I don't want to point you toward an account that its own terms say you are not eligible to use, or suggest changing your age or location to get around that. I can't recommend a free cloud API key that I can verify is both available and appropriate for you to use directly.

OpenAI's API terms allow under-18 use with parent or legal-guardian permission, but API billing is separate from ChatGPT. The current published credit benefit is for eligible Pro and Business subscriptions, not a general free API allowance for a Free account. 

OpenAI+2

That means our immediate no-cost brain remains local Qwen. For cloud API testing, an adult would need to review the provider's age, region, billing, and project-use terms and manage any account or payment that those terms require.
4. Downloading the upgraded local brain
The model we selected is Qwen3 1.7B, Q4_K_M quantization.


Qwen3 1.7B GGUF
Suitable first upgrade to benchmark
Approximately 1.28 GB · GGUF · Apache 2.0

Official GGUF repository

The exact Q4_K_M model file



ggml-org/Qwen3-1.7B-GGUF at main+1
Your phone's approximately 7.46 GiB of RAM makes this a reasonable candidate to test. The model weights are larger than the current 0.5B model, though, so the actual memory required during generation will be higher than the file size. We'll measure that rather than guess.

Download it into a new folder. This does not replace or stop your existing model.

In Termux:
command -v curl >/dev/null 2>&1 || pkg install curl

mkdir -p "$HOME/models/qwen3"
cd "$HOME/models/qwen3"

curl -L --fail --retry 5 -C - \
  -o Qwen3-1.7B-Q4_K_M.gguf \
  'https://huggingface.co/ggml-org/Qwen3-1.7B-GGUF/resolve/main/Qwen3-1.7B-Q4_K_M.gguf?download=true'


After it finishes:
ls -lh Qwen3-1.7B-Q4_K_M.gguf
sha256sum Qwen3-1.7B-Q4_K_M.gguf


The file should be around 1.28 GB. The hash command records its checksum for our integrity checks.

Do not change the running Qwen2 server yet. We will first confirm that the download completed, check the existing llama.cpp build supports this model, and benchmark Qwen3 separately. Only after that will we consider a new server port or switching models.
5. The four connection methods
Our phone already successfully served the local Qwen API to Kali over the same router. That's a proven connection, not a theory.
Our connection map
Redmi 15

Termux · llama.cpp · Qwen API :8080

Four possible paths

Same router
Already tested
Phone and Kali on the same LAN.


Phone hotspot
To test
Laptop connects through the phone's hotspot.


USB cable
To test
USB debugging and ADB forwarding.


Remote
To build
Private connection across the internet.




A. Same router
Already demonstrated:

Kali VM → 192.168.1.7:8080 → Qwen on phone

The API base address is:
http://192.168.1.7:8080/v1


This address may change when the router assigns a different IP, so eventually we should reserve the phone's address in the router.
B. Phone hotspot
The phone becomes the access point. The laptop joins its hotspot, and Kali attempts to reach the phone's API through the hotspot gateway address.

There is one VirtualBox detail: depending on the VM's network mode, Kali may not be able to see the same network as the Windows host. We will check the VM's adapter mode and the actual gateway before changing anything.
C. USB cable
For direct access to the phone's API, I prefer ADB port forwarding over relying on USB tethering's network address.

On Kali, the basic approach is:
sudo apt install adb
adb devices
adb forward tcp:8081 tcp:8080


Then test:
curl http://127.0.0.1:8081/v1/models


This requires USB debugging and authorization of your laptop. Only authorize your own trusted computer, and turn USB debugging off again when we're finished.

USB tethering is a separate feature. It gives the laptop internet through the phone; ADB forwarding gives it a direct route to the phone's local API.
D. From far away
For this, my first choice is Tailscale, a private device-to-device network built around WireGuard.
- It has a free Personal plan with unlimited devices and up to six users.
- It supports Android and Linux.
- It can connect your phone and Kali even when they are on different internet connections. 
  
  Tailscale+2
Official information: Tailscale.

We should not expose port 8080 directly to the public internet. Your current local server was started with --host 0.0.0.0 and no API key, so anyone on a network that can reach it may be able to send requests. Keep it on trusted networks until we add proper access control.
6. Can the phone or laptop communicate with real cloud APIs?
Yes, both can. A cloud API request is an HTTPS request. The model inference happens on the provider's server, not on your phone or laptop.
Phone as the API client
Technically capable

Termux can send HTTPS requests directly to a provider. The phone can also share its internet connection with the laptop over hotspot or USB tethering.

Laptop as the API client
Capable

Your laptop has enough computing capability for ordinary API requests. The cloud provider does the heavy inference work.

My preference is to use Kali Linux for the first cloud API tests. It has a more modern software and TLS environment than the Windows 7 host. The laptop's older operating system may have certificate, TLS, or SDK compatibility problems, but that does not mean the hardware is too weak.

The phone can also act as the internet gateway, but we do not need to turn it into a custom API proxy. Let the laptop send provider requests directly when connected through the phone's hotspot or USB tethering.
7. Which VPN should we use?
There are two different jobs here, and they should not be confused.

Private connection between our own devices: use a mesh VPN such as Tailscale, or a properly configured WireGuard connection. This is for connecting the phone and laptop securely when they are far apart.

Connecting to cloud API providers: a VPN is not normally required. An API provider's HTTPS endpoint is reachable directly when the provider supports your actual region and network. A VPN cannot make an unsupported country eligible, satisfy an age requirement, or replace a provider's identity and billing checks.

I would not choose a commercial VPN to work around provider eligibility or regional restrictions. First determine the actual country where the account and API will be used. Then check each provider's official availability rules.
8. The laptop and phone in our final architecture
Here is the arrangement I recommend:
NIGHTFALL / Lily

One controller, several possible inference sources

Phone

Local Qwen3 · local API server · optional API client · mobile network gateway


Laptop / Kali

Main controller · provider adapters · project development · cloud API client



Provider router

Selects a permitted local or cloud provider, checks availability, routes requests, and handles fallback.

Local model and eligible external APIs

Qwen locally, and cloud services only when account eligibility, provider terms, and billing are satisfied.


One security detail matters: the project reports a credential vault design, but the real Windows DPAPI persistence was not verified. Before inserting a real API key, we need to confirm how the current Linux/Kali environment protects it. Never paste an API key into this chat, a GitHub commit, or a screenshot.
9. Our working order from here
Priority	Task	Completion condition
1	Download Qwen3 1.7B	File complete and checksum recorded
2	Benchmark Qwen3	Quality, generation speed, RAM, stability
3	Router connection	Phone-to-Kali API works
4	Hotspot connection	Phone-to-Kali API works
5	USB connection	ADB or tether path works
6	Remote connection	Private phone-to-Kali access works
7	API controller audit	Current provider code and credential path verified
8	First eligible real API test	One genuine successful request, with controlled usage
9	Provider expansion	Additional adapters and fallback tested
My recommendation: we should not rush into collecting API keys yet. The local model and networking are our foundation. Once they are stable, the API controller can become the bridge between local and cloud intelligence.

One detail will help me make the API and VPN compatibility recommendations precise: which country are you physically connecting from when you use these services? Your apparent internet location can differ from your actual location, so I don't want to build the provider plan around a mistaken region.