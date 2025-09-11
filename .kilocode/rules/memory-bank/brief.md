Mission: Customize Kilo Code to perform software development subtasks in a structured way which follow software engineering best practices.  Deepen the orchestration hierarchy by adding a Manage mode which manages each subtask involving significant code changes or feature implementation.  


Create a Kilo-Code Manager custom_mode which takes tasks from the Orchestrator and delegates to other modes in sequence to enforce good software engineering practices.  It will ensure that the tests are planned out, new git branches are made for the feature tests are written and run, issues are raised to the debugger level when needd,docs are written, code is simplified, changes are committed to git, changes are audited for security, and PRs are submitted and reviewed.

# Desired Behavior

1. The system should make intelligent use of Git, with a new branch for each feature and PRs as the mechanism for merging code
2. The architect and orchestrator should define subtask dependencies, so that work can continue on non-blocked subtasks while waiting for PRs to be approved.
3. Debug mode should make less use of lengthy bash commands which aren't on the auto-approve list. 
4. Manager, Code, and Debug modes should make use of vetted Bash/Python scripts in the `scripts/` directory. These can streamline steps like verifying the environment, running pipelines, starting training runs, etc.  Scripts should be vetted by the security auditor before being approved for use.  A list of approved scripts should be kept in the memory-bank.
5. Code mode split into junior-coder and senior-coder (more powerful LLM).  The two should switch to optimize costs based on task difficulty, with junior-code escalating harder problems to senior-code before calling for a new Debug task with the most powerful LLM.
6. The system should work autonomously as much as possible, while still maintaining safety to the host machine and remote repository. The manager will commonly be given a task on a fresh git branch with all actions autoapproved except for "Question", including a curated list of commands.

# Outputs:
The custom configuration file should be organized into manager_config/.kilocode/ so that they can be copied into a new project and configure the project to use the manager workflow and new custom modes appropriately.

## Suggestion docs
### command_suggestions.md
    Suggestions on how the user should configure "Execute" auto-approve settings to work with the manager workflow. The context is development within a project folder on a linux machine. The analysis should balance autonomous operation with risks.  Critical risks are limiting damage to the remote repository and the host machine. Kilo Code should not modify files outside of the project folder.
    List of command prefixes with:
    - usage
    - benefits
    - risk
    - mitigations
    - cost-benefit analysis
    - suggested rules to limit usage of the command.

## New custom mode .yaml defs
### manager:
    Create a Kilo-Code Manager custom_mode which takes tasks from the Orchestrator and delegates to other modes in sequence to enforce good software engineering practices.  It will ensure that the tests are planned out, new git branches are made for the feature tests are written and run, issues are raised to the debugger level when needd,docs are written, code is simplified, changes are committed to git, changes are audited for security, and PRs are submitted and reviewed.  Manager should 
### pytest-engineer
    Adds and improves tests for python and JS/TS code.  Based on the test-engineer marketplace custom mode, but should have more specific custom instructions and a when-to-use section specifying that it should be used to create tests *before* the code it tests is written.  Code and especially Debug modes should also be encouraged to switch to the pytest-engineer when tests need to be modified, rather than having the manager/orchestrator start a new task for it.  
### security-auditor
    Audits code to ensure it is safe before allowing gates to pass, or provides a list of issues which need to be fixed.
    - architecture gate if the feature is judged to be risky
    - scripting gate to vet scripts before adding them to the approved list, ensuring they aren't going to cause damage to the system or important data
    - security audit gate to check safety of full feature code before Code Review
### junior-code
    Basicall code mode , but using a fast and inexpensive LLM.  Should be used for simpler coding tasks
### senior-code
    Basically code, but runs a more expensive and powerful LLM.  Should be used for harder code tasks, or escalated to when the standard coder is having issues, before starting a new debug task.

## Project custom instructions
    A set of instructions to guide existing modes to work with this management flow properly.

## Project Rules
    To guide safe use of the auto-approved actions.
    Should specify 

## Validation Plans
    I intend to test and validate this code in a different repository by A/B testing it against base Kilo Code.  They will work on different clones of the same repository, with the same instruction brief.  They will be judged on quality of final code, amount of required user interaction, and development speed.



