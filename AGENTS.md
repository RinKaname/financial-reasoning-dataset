# AGENTS.md — RinKaname/financial-reasoning-dataset

> Migrated from Google Jules memories for Google Antigravity.

## Workflow & Preferences

- Before making code changes, enter deep planning mode: ask clarifying questions to confirm assumptions and requirements (avoiding questions whose answers can be derived directly from the codebase). Create an execution plan only after requirements are clear; once approved, execute autonomously without asking for further confirmation unless blocked.

## Build, Run & Test

- The custom grading script (python/grade.py) must handle missing or NaN predictions gracefully (e.g., bypassing them to score as incorrect) rather than raising a ValueError, to avoid crashing the platform's automated evaluation test suite.
- For machine learning competition formats (like Shipd.ai), the dataset file structure must include: test/test.jsonl (competitor-facing, containing only id and question), test/solution.jsonl (hidden ground truth containing id, question, cot, answer), and a sample_submission.csv template containing id and realistic dummy values (not lazy placeholders) in the answer column.
- The evaluation test set (test/test.jsonl and test/solution.jsonl) must be topically balanced to accurately represent the domain distribution of the training set (e.g., Quant, VC, PE, M&A, Restructuring) with strictly no question overlap.
- The preferred workflow for adding data is to create temporary Python scripts (e.g., prepare_batch_X.py) that generate the formatted JSONL content and append it to train/train.jsonl. These scripts should be deleted after successful execution, but raw input files (Markdown/JSON) must be retained.

## Architecture & Project Notes

- Platform-related setup scripts, such as grade.py and prepare.py, must be placed in a python/ directory within the repository.
- To prevent web search cheating and pass platform security checks, a python/prepare.py script is used to add noise (e.g., synonym replacement) to the text content and generate deterministic MD5 hashed IDs for the datasets.
- To maximize the originality score on the platform, challenge.md must contain a 'Related Work & Differentiation' section that explicitly cites related datasets (e.g., Sanscritic/finance-pro-bench) and contrasts them with this challenge's methodology.
- When creating a Shipd.ai (Eris) challenge, the problem description (e.g., challenge.md) must adhere to a specific template including sections for Title, Overview, Evaluation (providing the full grade.py script snippet), Dataset, and Submission (specifying a CSV format with id and prediction/answer columns, and a concrete markdown code block example showing exactly what the CSV rows look like).
- Exact Match grading logic must use strict string comparison (no numeric or float tolerance) after text normalization (lowercasing, and removing punctuation, articles, and extra whitespace).
- For Shipd.ai Eris challenges, the custom grading script (grade.py) must have the signature def grade(submission: pd.DataFrame, answers: pd.DataFrame) -> float: and strictly use the answer column for predictions.
- The official documentation description for the dataset's origin is: 'The data was synthetically generated using Gemini AI guided by a human financial expert with experience in quantitative finance.'
- Training datasets should be saved to train/train.jsonl in JSONL format and must include a unique id field (e.g., train_XXXX), along with question, answer, and cot fields (the cot content must be enclosed in <think>...</think> tags).
- When documenting synthetic datasets (e.g., dataset.md), adhere to Shipd.ai guidelines by including sections for Overview, File Structure, Features (markdown table), and Notes detailing the generation process, realistic distributions, and controlled complexity.
- When generating expert dialogues or case studies (e.g., Hedge Fund Portfolio Manager scenarios), authentic industry lexicon (e.g., 'Pod Shop', 'GMV', 'Dollar Neutral') must be used to ensure high-quality, realistic content.
- Generated synthetic questions in Markdown must be phrased as complete questions or imperative instructions (e.g., 'Explain X...') rather than simple topic lists to ensure high-quality dataset output.
- The content of the dataset must be highly specialized, covering advanced topics (stochastic calculus, ML, hedge funds) as well as professional domains like Venture Capital, Private Equity, Investment Banking (M&A), and Restructuring.
- When user-provided input is exhausted, the agent is authorized to generate synthetic curriculum and questions (e.g., for M&A and Restructuring) to continue dataset expansion toward the project goal.
- Dataset quality validation should involve generating a statistical report that includes total entry count, average character lengths for Chain-of-Thought and Answers, and domain topic distribution.
- For 'Entry-Level' scenarios (e.g., in Venture Capital and Private Equity), the CoT and Answers should adopt a 'teaching mode' style that prioritizes clear, educational explanations while maintaining professional accuracy.
- When validating file operations (such as line counts after appending data), verification scripts must account for potential file system buffering or synchronization delays in the environment.
- Source questions are provided in Markdown files (e.g., agents.md, new_questions_*.md) using the format **X.Y.Z - LEVEL**: Question text, which must be parsed into intermediate JSON files before processing.
- For large dataset generation tasks, the user approves of a batched approach which requires precise index management to prevent data gaps or overlaps.
- The user intends to create a total training dataset of 2000 entries, incrementally building it in batches.
- When generating datasets, duplicate questions must be identified and removed.
- For dataset creation tasks, the user demands high-quality, deep, and accurate content (specifically for Chain-of-Thought and Answers), explicitly avoiding generic or fully automated outputs.
