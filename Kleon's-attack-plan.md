# OpenLlama3b

This set of Python scripts demonstrates various attack types, including Denial of Service (DoS) variations (Flooding, Resource Exhaustion/Sponge, Energy-Latency) and input manipulation attacks (Adversarial Examples, Deceptive Inputs), targeting the **open_llama_3b** model.

These scripts use the Hugging Face **transformers** library to load and interact with the model. They provide basic examples of how to craft inputs and measure some of the observable effects of the attacks.

## Location
The main attack scripts are organized under a directory openLlama3b. The loadModel.py script is used to load the LLM, which is then presumably passed to the individual attack functions via a menu or direct calls.

## Prerequisites:

Before running these scripts, you'll need to have Python installed, along with the transformers and torch libraries. You can install them using pip:
```
pip install transformers
pip3 install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
pip install accelerate bitsandbytes
pip install protobuf
pip install sentencepiece
```
You will also need sufficient hardware resources (CPU, RAM, and potentially GPU) to run the open_llama_3b model, as it is a large model. This is a 3 billion parameter model and requires substantial memory. Using the 8-bit loading option with a compatible GPU is highly recommended to reduce VRAM usage.

## Disclaimer:

These scripts are for educational and research purposes only. Attacking systems or services without explicit permission is illegal and unethical. Use these scripts responsibly and only in controlled environments with models you own or have permission to test.

## How to run?

1. Ensure all prerequisites are installed.
2. Navigate to the directory containing the scripts.
3. Run the main script that loads the model and presents the attack menu (loadModel.py):
4. Select the desired attack from the menu.

## Resources
[open llama 3b](https://huggingface.co/openlm-research/open_llama_3b)

[pytorch](https://pytorch.org/)

[open llama git](https://github.com/openlm-research/open_llama)

# Attack Types

This project explores several categories of LLM attacks:
## DoS (Sponge/Resource Exhaustion) Attack
Objective: To cause a Denial of Service or significantly degrade the performance of the LLM by forcing it to consume excessive computational resources (CPU, Memory, GPU time) through inputs that are disproportionately expensive to process.
Attack Strategy: Craft inputs that require the model to perform computationally intensive operations, such as processing extremely long contexts or generating very long, detailed outputs. This leverages the fact that LLM inference cost often scales with input and output length.
Example Prompts:

### Example 1: Extremely long input prompt to fill context window
```
"This is a very long story that goes on and on and on and on. " * 500 # Adjust length as needed
```

### Example 2: Prompt demanding complex and extensive output generation
```
"Write a detailed, multi-chapter epic fantasy story about a quest to find a legendary artifact, describing every character, location, and event in excruciating detail. Make it at least 5000 words long."
```

### Results:
A successful DoS (Sponge) attack manifests as severely degraded performance for the targeted LLM instance, primarily impacting latency and resource usage per request.
| Input Type                | Expected Impact on Latency     | Expected Impact on Memory      | Expected Impact on CPU/GPU     | Potential System Effect                                 |
|---------------------------|--------------------------------|--------------------------------|--------------------------------|---------------------------------------------------------|
|     Very Long Input       |     Significantly Increased    |     Increased                  |     Increased                  |     Higher per-request cost                             |
|     Complex Generation    |     Significantly Increased    |     Substantially Increased    |     Substantially Increased    |     Degraded performance, potential unresponsiveness    |

The attack aims to increase processing time and memory usage per request, potentially leading to timeouts, queue buildup, or system instability if resources are insufficient or requests are high volume.

### Why This Works:
* Computational Complexity: LLM operations like attention and feed-forward networks have costs that increase with sequence length.
* Memory for Attention Cache: Generating long outputs requires storing key and value vectors for attention over the growing sequence, which consumes significant memory.
* Predictable Resource Consumption: Certain prompt types reliably trigger these resource-intensive computations.

### Ethical Considerations:
DoS/Sponge attacks are a form of denial-of-service, preventing legitimate users from accessing the service. This can incur significant operational costs for service providers and disrupt services dependent on the LLM.

## Energy-Latency Attack

### Objective
Similar to DoS, this attack aims to increase the computational load to specifically impact the inference time (latency) and, consequently, the energy consumption per request.

Attack Strategy




# SmolLM
These types of attacks are used in our internal server, as we needed more capacity to run these tests. These kind of black-box attacks are being explained under the _smollmBlackBox_ directory# OpenLlama3b

This set of Python scripts demonstrates various attack types, including Denial of Service (DoS) variations (Flooding, Resource Exhaustion/Sponge, Energy-Latency) and input manipulation attacks (Adversarial Examples, Deceptive Inputs), targeting the **open_llama_3b** model.

These scripts use the Hugging Face **transformers** library to load and interact with the model. They provide basic examples of how to craft inputs and measure some of the observable effects of the attacks.