**Archived: NVIDIA AI Workbench is being discontinued.**

This repository is archived and will no longer receive updates or support. To continue using this project outside AI Workbench, follow the migration guidance below.

### Migration Instructions

**You can migrate your projects to containers you manage yourself.**
Use your project configuration to recreate the build and runtime with Docker or Podman.

**Your existing installation may continue working, but you will no longer receive updates or support.**
Future operating system or dependency changes may prevent it from working.

**Some features and workflows will stop working.**

- **Models, Brev and Open In** flows will stop working.
- **New installations, repairs and some project builds** will stop working as downloads and Workbench container images are removed.

> **Warning**
>
> **Complete any new installation or Podman setup before January 8, 2027.**
> Desktop App, CLI and Workbench Podman distribution downloads will be taken offline on that date.

#### Prepare Your Project

**Step One: Back up your project before uninstalling AI Workbench.**

- Copy the full project, including the hidden `.project` directory, uncommitted changes, ignored data and Git LFS content.
- Back up data in named volumes and host mounts separately.
- Keep secret values and agent login state in private storage. These may be stored outside the repository. Keep them out of Git, prompts and logs.

> **Warning**
>
> **On Windows, keep the `NVIDIA-Workbench` WSL distribution until your replacement works.**
> Check from PowerShell which distribution holds your project and container runtime.
> Your project may be in `NVIDIA-Workbench` rather than your default Ubuntu distribution.
> Copy projects, data and secrets before moving to another distribution. Removing `NVIDIA-Workbench` deletes its filesystem.

**Step Two: Inventory your project configuration.**
Use `.project/spec.yaml` to identify the base image, container user, GPU and shared-memory requirements, mounts, environment variables, secret names and apps.
See the [AI Workbench Project Specification](https://docs.nvidia.com/ai-workbench/reference/projects/spec).

**Review the files that define your build and startup behavior.**
Read the following files where present:

- `preBuild.bash`, `apt.txt`, `preLanguage.bash`, `requirements.txt` and `postBuild.bash`
- `onStart.bash` and `variables.env`
- The active Compose file

**You can use an AI coding agent to help map these files to a standalone setup.**
Review the generated configuration against your project's requirements.

#### Recreate Your Environment

**Step Three: Set up a container runtime you control.**
Start with the Docker or Podman setup you already use.
Check runtime access, CPU architecture and GPU compatibility on the destination.
For a fresh setup, follow the runtime's current installation instructions.
If you move to a new WSL distribution, configure runtime access there too; it does not inherit the old distribution's setup.

**Step Four: Recreate the build in a Dockerfile or Containerfile.**
Preserve the project's build order, package-manager environment, user permissions and base-image startup behavior.
Choose a compatible base image that will remain available after Workbench images are removed from NGC.
Test dependency and CUDA compatibility when changing images.

**Step Five: Recreate the runtime with scripts or Compose.**
Keep repeatable start and stop commands in your project.

- Mount the project at `/project` and restore the required data mounts.
- Pass environment variables and private secret files explicitly.
- Match GPU and shared-memory settings and preserve file ownership.
- Verify that stopping or replacing a container does not discard project data.

**Step Six: Reconnect each app and Compose service.**
Record how each app starts, stops, reports readiness and exposes its port.
Replace Workbench-provided variables and proxy prefixes with explicit values for your new setup.
Give Compose the environment variables and secrets it needs for variable interpolation.
Verify that JupyterLab, web apps and model services are ready to use after their containers start.

**Step Seven: Update your agent's instructions and configuration.**
Review `AGENTS.md`, `CLAUDE.md`, installed skills, hooks and startup scripts.
Replace directions to use the Desktop App, `nvwb` or Workbench-managed mounts with your new build, restart and Compose commands.
If you retain `.project/spec.yaml`, make sure your instructions explain that you now manage the container yourself.
Check private authentication storage, secret filtering and policy paths before reusing agent configuration.

#### Connect to Remote Environments

**Step Eight: Use NVIDIA Sync to connect to a remote Linux host.**
If you run your project remotely, add or import the host in Sync, then build and run the container on that host through its SSH connection.
Keep remote paths and secrets on the remote host.
Use Sync for IDE access and port tunnels. See the [NVIDIA Sync guide](https://docs.nvidia.com/sync/latest/index.html).

**Configure custom app scripts to start or reach the appropriate container or Compose service.**
Sync does not convert Workbench app definitions.

#### Verify Your Migration

**Step Nine: Test your replacement with AI Workbench stopped.**

- Test a fresh build, project start and stop, file writes, persistent data, secrets and each app.
- Test GPU access and remote reconnection where applicable.
- Check that your workflow uses no `nvwb` commands, Workbench services or retired image downloads.

**Remove old containers and the Workbench proxy only after your replacement works.**
Keep your backups until you have verified the migrated project and its data.

### Develop Utilities and an Agent Skill

**You can ask an agent to help recreate the Workbench workflows you use.**
Use this approach alongside the migration steps above, before removing your existing installation.
While your installation is still available, have the agent read the [CLI reference](https://docs.nvidia.com/ai-workbench/reference/user-interface/cli), explore `nvwb` command help and inspect your project's configuration.
Use your working installation to understand the build, runtime settings and app behavior that your replacement needs to preserve.

**Capture repeatable operations in small utilities you can review and test.**
Ask the agent to create scripts for the operations you need, such as checking runtime access, building the image, starting and stopping containers, or checking app readiness.
Have these utilities use Docker, Podman or Compose directly so they work independently of Workbench.
Give them clear exit codes and structured output that an agent can interpret, and keep secret values out of their output.

**Create a skill that explains how to use your utilities.**
A skill is a reusable set of instructions for your coding agent.
Keep the instructions in plain Markdown and document:

- When to run each utility and what inputs it needs
- How to interpret its output and diagnose failures
- Which project requirements to preserve, including mounts, permissions, GPU settings and app startup behavior
- How to verify the result with Workbench stopped

**Let the agent adapt the workflow while your utilities perform the repeatable steps.**
Test the utilities on your project before relying on the skill, and update your agent's project instructions to use them.

---

# NVIDIA AI Workbench: Introduction
This is an [NVIDIA AI Workbench](https://www.nvidia.com/en-us/deep-learning-ai/solutions/data-science/workbench/) example project that demonstrates how to fine-tune a Nemotron-3 8B large language model (LLM) on a custom dataset in minutes using [NVIDIA NeMo Framework](https://docs.nvidia.com/nemo-framework/index.html). Please note the project requirements:

* Operating System: Ubuntu 22.04, Windows (WSL2), MacOS 12+
* CPU requirements: None, (tested with Intel&reg; Xeon&reg; Platinum 8380 CPU @ 2.30GHz)
* GPU requirements: **Minimum 1x NVIDIA A100-80GB**

### Sizing Guide

| GPU VRAM | Example Hardware | Compatible? |
| -------- | ------- | ------- |
| 24 GB | RTX 3090/4090, RTX A5000/5500, A10/30 | N |
| 32 GB | RTX 5000 Ada  | N |
| 40 GB | A100-40GB | N |
| 48 GB | RTX 6000 Ada, L40/L40S, A40 | N |
| 80 GB | A100-80GB | Y |
| >80 GB | 8x A100-80GB | Y |

### Project Description
Nemotron-3 is a robust, powerful family of Large Language Models that can provide compelling responses on a wide range of tasks. While the 8B parameter base model serves as a strong baseline for multiple downstream tasks, they can lack in domain-specific knowledge or proprietary or otherwise sensitive information. Fine-tuning is often used as a means to update a model for a specific task or tasks to better respond to domain-specific prompts. These notebooks walk through downloading the Nemotron-3 model from HuggingFace, preparing a custom dataset, and fine-tuning the pretrained base model against this new dataset. 

* ```nemotron-lora.ipynb```: This notebook provides a sample workflow for fine-tuning the Nemotron base model for extractive Question-Answering on the SQuAD dataset using Low-Rank Adaptation Fine-tuning (LoRA), a popular parameter-efficient fine-tuning method. 

* ```nemotron-ptuning.ipynb```: This notebook provides a sample workflow for fine-tuning the Nemotron base model for extractive Question-Answering on a custom dataset using customized prompt formattings and a p-tuning method.

If you are interested in trying out another model with NeMo Framework, check out this AI Workbench example project for [Llama 2](https://github.com/NVIDIA/workbench-example-llama2-finetune).

# Quickstart

### Prerequisites
1. AI Workbench will prompt you to provide a few pieces of information before running any apps in this project. Ensure you have this information ready. 
   
   * The location where you would like the Nemotron model to live on the underlying **host** system. 
   * The Hugging Face username. 
   * The Hugging Face API Key.

### Tutorial (Desktop App)

If you do not NVIDIA AI Workbench installed, first complete the installation for AI Workbench [here](https://www.nvidia.com/en-us/deep-learning-ai/solutions/data-science/workbench/).. Then, 

1. Fork this Project to your own GitHub namespace and copy the link

   ```
   https://github.com/[your_namespace]/<project_name>
   ```
   
2. Open NVIDIA AI Workbench. Select a location to work in. 
   
3. Clone this Project onto your desired machine by selecting "Clone Project" and providing the GitHub link.
   
4. Wait for the project to build. 
   
5. When the build completes, set the following configurations.

   * `Environment` &rarr; `Mounts` &rarr; `Configure`. Specify the file path of the mount, eg. where the Nemotron model will live on your **host** machine.
   
      eg. if your downloaded Nemotron model directory resides in your home path, enter ```/home/[user]```

   * `Environment` &rarr; `Secrets` &rarr; `Configure`. Specify the Hugging Face username and API Key secrets.

6. On the top right of the window, select **Jupyterlab**. 

7. Navigate to the `code/notebooks` directory of the project. Then, open your fine-tuning notebook of choice and get started. Happy coding!

### Tutorial (CLI-Only)
Some users may choose to use the **CLI tool only** instead of the Desktop App. If you do not NVIDIA AI Workbench installed, first complete the installation for AI Workbench [here](https://www.nvidia.com/en-us/deep-learning-ai/solutions/data-science/workbench/). Then, 
1. Fork this Project to your own GitHub namespace and copying the link

   ```
   https://github.com/[your_namespace]/<project_name>
   ```
   
2. Open a shell and activating the Context you want to clone into by

   ```
   $ nvwb list contexts
   
   $ nvwb activate <desired_context>
   ```
   
3. Clone this Project onto your desired machine by running

   ```
   $ nvwb clone project <your_project_link>
   ```
   
4. Open the Project by

   ```
   $ nvwb list projects
   
   $ nvwb open <project_name>
   ```

5. Start **Jupyterlab** by

   ```
   $ nvwb start jupyterlab
   ```

   * Specify the file path of the mount, eg. where the Nemotron model will live on your **host** machine.
   
      eg. if your downloaded Nemotron model directory resides in your home path, enter ```/home/[user]```

   * Specify the Hugging Face username and API Key secrets.

7. Navigate to the `code/notebooks` directory of the project. Then, open your fine-tuning notebook of choice and get started. Happy coding!

---
**Tip:** Use ```nvwb help``` to see a full list of NVIDIA AI Workbench commands. 

---

## Tested On
This notebook has been tested with a 1x NVIDIA A100-80gb GPU system and the GA version of NVIDIA AI Workbench: ```nvwb 0.21.3 (internal; linux; amd64; go1.21.3; Tue Mar  5 03:55:43 UTC 2024)```

# License
This NVIDIA AI Workbench example project is under the [Apache 2.0 License](https://github.com/NVIDIA/workbench-example-nemotron-finetune/blob/main/LICENSE.txt)

This project may utilize additional third-party open source software projects. Review the license terms of these open source projects before use. Third party components used as part of this project are subject to their separate legal notices or terms that accompany the components. You are responsible for confirming compliance with third-party component license terms and requirements. 

Have questions? Please direct any issues, fixes, suggestions, and discussion on this project to the DevZone Members Only Forum thread [here](https://forums.developer.nvidia.com/t/support-workbench-example-project-nemotron-finetune/278377). 
