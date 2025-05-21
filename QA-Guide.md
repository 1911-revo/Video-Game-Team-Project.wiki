# Unity Game Development QA Guide

## Overview
This guide outlines the quality assurance process for our Unity game development workflow. Following these steps ensures code quality and maintains project stability.

## QA Process

### 1. Functionality Verification
- Verify that all implemented features function as intended
- Test edge cases and potential failure points
- Ensure new features don't conflict with existing systems

### 2. Scene Saving
- **IMPORTANT:** Always use `Ctrl+S` to save your Unity scene before committing
- Unsaved scenes will not be included in your commits, causing integration issues
- Verify in your project panel that all modified assets show an asterisk (*) before saving

### 3. Branch Management
- After pushing changes to your branch, create a Pull Request (PR)
- Assign an appropriate reviewer to your PR
- Include a clear description of changes and any testing notes

### 4. Reviewer Testing
- Reviewer must pull the branch and test functionality on their machine
- Verify that the implementation works as expected in a clean environment
- Check for any platform-specific issues or dependencies

### 5. Approval Process
- Once functionality is verified on reviewer's machine, they can proceed with code review
- Review should focus on code quality, performance, and adherence to project standards
- After successful review, the PR can be approved and merged