# towards_interpretable_softprompts
Final project for CS282BR.

### BaselineSoftPromptReplication.ipynb file:
Includes the baseline implementation, as outlined in the following paper, “The Power of Scale for Parameter-Efficient Prompt Tuning” (Lester et al. 2021)

### InterpretableSoftPromptMidpoint.ipynb file:
Includes implementation representing our midterm progress, which includes preliminary results and code for Projected Gradient Descent (PGD), Soft Prompts for the T5 Model on the BoolQ Dataset, and RLPrompt.

### rl-prompt directory:
All the code for our experiments and results using RLPrompt on two tasks, namely Few Shot Sentiment Classification and Text Style Transfer, is included in this directory. Perplexity regularized rewards were used for both the tasks and can be found in the following files - [Few-shot sentiment classification reward](rl-prompt/examples/few-shot-classification/tst_reward_with_regularization.py), [Text style transfer reward](rl-prompt/examples/text-style-transfer/tst_reward_style_transfer_with_regularization.py). Commands for running the experiments are in the respective subfolders of the two tasks in rl-prompt directory.
