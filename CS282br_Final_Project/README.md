# Towards Interpretable Soft Prompts

#### by Oam Patel, Jason Wang, Nikhil Nayak

Final project for CS282BR.

### BaselineSoftPromptReplication.ipynb file:
Includes the baseline implementation, as outlined in the following paper, “The Power of Scale for Parameter-Efficient Prompt Tuning” (Lester et al. 2021)

### InterpretableSoftPromptMidpoint.ipynb file:
Includes implementation representing our midterm progress, which includes full results and code for Soft Prompts and Hard Prompts Made Easy (PEZ) for T5-small on the BoolQ Dataset.

### rl-prompt directory:
Includes implementation representing our final progress with RLPrompt. All the code for our experiments and results using RLPrompt on two tasks, namely Few Shot Sentiment Classification and Text Style Transfer, is included in this directory. Perplexity regularized rewards were used for both the tasks and can be found in the following files - [Few-shot sentiment classification reward](rl-prompt/examples/few-shot-classification/tst_reward_with_regularization.py), [Text style transfer reward](rl-prompt/examples/text-style-transfer/tst_reward_style_transfer_with_regularization.py). Commands for running the experiments are in the respective subfolders of the two tasks in rl-prompt directory (our custom reward is already active by default).