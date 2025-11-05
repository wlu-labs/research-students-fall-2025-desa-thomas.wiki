## Week 1
*Sep 7 – Sep 13*

Conducted a literature review of the following articles related to Federated Learning and Intelligent Transportation Systems:
- A Survey of Federated Learning for Connected and Automated Vehicles
- Federated Continual Learning: Concepts, Challenges, and Solutions
- Integrating LLMs with ITS: Recent Advances, Potentials, Challenges, and Future Directions
- Towards Explainable Traffic Flow Prediction with Large Language Models
- Federated Learning Intersection Vehicle Trajectory Prediction Scheme Within Digital Twin

## Week 2
*Sep 14 – Sep 20* 

Installed the `flower.ai` Federated Learning framework in a virtual environment on my local machine. Completed the “Getting Started with Flower” tutorial, which introduced the core components of a Flower application. Successfully ran a federated learning simulation locally to verify the setup.

## Week 3
*Sep 21 – Sep 27*

Cloned the `flowertune-llm` project from the `flower.ai` examples repository. Installed all dependencies and attempted to run the project locally. The project fine-tunes a pretrained large language model from the Hugging Face Hub within a federated environment. However, since it relies on `bitsandbytes` quantization, which requires a GPU, I encountered errors due to the lack of GPU support on my machine.

To overcome this limitation, I registered for access to Compute Canada’s High-Performance Computing (HPC) resources as a part of Dr. Sehra's research group and received approval shortly after. Once access was granted, I added my SSH key to my Compute Canada account and successfully connected to the cluster through my terminal.

## Week 4
*Sep 28 – Oct 4*

Cloned the `flowertune-llm` project into the directory `projects/def-sukhjit-ab/tomdesa/` on the `nibi.computecan.ca` cluster. Created a virtual environment for the project and installed all required dependencies. To confirm that the setup was functioning correctly, I ran the `flowertune-llm` simulation on an interactive GPU node with 5 server rounds and 3 clients. The simulation completed successfully, and the resulting models were saved in the `flowertune-llm/results` directory.

## Week 5
*Oct 5 – Oct 11*

Cloned the `xTP-LLM` project onto the Compute Canada Nibi cluster to run its fine-tuning script with GPU support. Created a `wandb` account to log the training and computation metrics of xTP-LLM.

Began setting up the environment for running `xTP-LLM`. The project’s dependencies were listed in a Conda `environment.yaml` file, but since Conda is not available on the cluster (and is quite large), I worked instead with a `python -m venv` virtual environment (I am also more familiar with it). To convert the dependency list, I generated a `requirements.txt` file using [pipreqs](https://github.com/bndr/pipreqs), a useful Python module that automatically creates it for the project. 
## Week 6 
*Oct 12 - Oct 18*

Continued setting up the environment on the Nibi cluster to run `xTP-LLM`. Another challenge I faced was that `xTP-LLM` was developed using Python 3.8.18, which is an older version than the one I used for running the Flower simulation. Since I wanted to integrate `xTP-LLM` with Flower, I aimed to use a consistent Python version across both environments.

As I installed the dependencies, I encountered several conflicts, such as:
- Version mismatches between packages
- Packages unavailable on the cluster
- Deprecation errors like “module ______ has no attribute [deprecated function]”

I resolved each issue by updating the conflicting packages, finding replacements for deprecated functions, or commenting out nonessential lines when appropriate.

After resolving these issues, I successfully ran a test job on a batch compute node and confirmed that the logging was being reported to `wandb`. During this test run, I quickly realized that the fine-tuning script would require more than 50 hours to complete, so I needed to submit a request for a longer job duration.
