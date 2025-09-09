Mission: Customize Kilo Code to perform software development subtasks in a structured way which follow software engineering best practices.  Deepen the orchestration hierarchy by adding a Manage mode which manages each subtask involving significant code changes or feature implementation.  


Create a Kilo-Code Manager custom_mode which takes tasks from the Orchestrator and delegates to other modes in sequence to enforce good software engineering practices.  It will ensure that the tests are planned out, new git branches are made for the feature tests are written and run, issues are raised to the debugger level when needd,docs are written, code is simplified, changes are committed to git, changes are audited for security, and PRs are submitted and reviewed.

# Desired Behavior

1. The system should make intelligent use of Git, with a new branch for each feature and PRs as the mechanism for merging code
2. The architect and orchestrator should define subtask dependencies, so that work can continue on non-blocked subtasks while waiting for PRs to be approved.
3. Debug mode should make less use of lengthy bash commands which aren't on the auto-approve list. 
4. Manager, Code, and Debug modes should make use of vetted Bash/Python scripts in the `scripts/` directory. These can streamline steps like verifying the environment, running pipelines, starting training runs, etc.  Scripts should be vetted by the security auditor before being approved for use.  A list of approved scripts should be kept in the memory-bank.
5. Code mode split into junior-coder and senior-coder (more powerful LLM).  The two should switch to optimize costs based on task difficulty, with junior-code escalating harder problems to senior-code before calling for a new Debug task with the most powerful LLM.

# Outputs:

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

## Global custom instructions
    To guide existing modes to work with this management flow properly.

