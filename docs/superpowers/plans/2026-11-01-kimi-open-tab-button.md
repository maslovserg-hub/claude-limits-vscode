# Kimi Open Tab Button Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a Kimi icon to the VS Code editor title toolbar that opens Kimi Code chat in a new tab.

**Architecture:** AI Limits contributes its own `claudeLimits.openKimiInTab` command with the existing Kimi font icon. The command delegates to Kimi Code's native `kimi.openInTab` command and reports a clear error when Kimi Code is unavailable.

**Tech Stack:** TypeScript, VS Code Extension API, Vitest, vsce.

---

## File Structure

- Modify `src/extension.test.ts`: capture the new command, mock command execution and error messages, and test success and failure behavior.
- Modify `src/extension.ts`: register the delegating command during extension activation.
- Modify `package.json`: declare the command, its Kimi icon, and its `editor/title` menu contribution.
- Modify `README.md`: document the toolbar shortcut and command.
- Build output: `dist/extension.js` and `claude-limits-0.4.0.vsix`, produced by the existing compile and package scripts.

### Task 1: Command Delegation

**Files:**
- Modify: `src/extension.test.ts`
- Modify: `src/extension.ts`

- [ ] **Step 1: Extend the VS Code mock and add failing tests**

In the `vi.hoisted` state in `src/extension.test.ts`, add these fields after `refreshCommand`:

```ts
  openKimiCommand: undefined as undefined | (() => Promise<void>),
  executedCommands: [] as string[],
  errorMessages: [] as string[],
  kimiOpenFails: false,
```

Extend the mocked `window` object so it also contains:

```ts
    showErrorMessage: (message: string) => {
      state.errorMessages.push(message);
      return Promise.resolve(undefined);
    },
```

Replace the mocked `commands` object with:

```ts
  commands: {
    registerCommand: (id: string, callback: any) => {
      if (id === 'claudeLimits.refresh') state.refreshCommand = callback;
      if (id === 'claudeLimits.openKimiInTab') state.openKimiCommand = callback;
      return { dispose() {} };
    },
    executeCommand: async (id: string) => {
      state.executedCommands.push(id);
      if (state.kimiOpenFails) throw new Error('command not found');
    },
  },
```

In `beforeEach`, reset the new state:

```ts
    state.openKimiCommand = undefined;
    state.executedCommands = [];
    state.errorMessages = [];
    state.kimiOpenFails = false;
```

Add these tests inside `describe('extension integration', ...)`:

```ts
  it('opens Kimi Code in a new editor tab', async () => {
    await start();
    await state.openKimiCommand!();
    expect(state.executedCommands).toEqual(['kimi.openInTab']);
    expect(state.errorMessages).toEqual([]);
  });

  it('explains when Kimi Code cannot be opened', async () => {
    state.kimiOpenFails = true;
    await start();
    await state.openKimiCommand!();
    expect(state.executedCommands).toEqual(['kimi.openInTab']);
    expect(state.errorMessages).toEqual([
      'Kimi Code is not available. Install and enable the Kimi Code extension to open a chat tab.',
    ]);
  });
```

- [ ] **Step 2: Run the integration tests and verify the new tests fail**

Run:

```bash
npm test -- src/extension.test.ts
```

Expected: the two new tests FAIL because `state.openKimiCommand` is undefined; existing tests are unaffected.

- [ ] **Step 3: Register the command**

In `src/extension.ts`, immediately after the existing `claudeLimits.refresh` registration, add:

```ts
  context.subscriptions.push(vscode.commands.registerCommand('claudeLimits.openKimiInTab', async () => {
    try {
      await vscode.commands.executeCommand('kimi.openInTab');
    } catch {
      vscode.window.showErrorMessage('Kimi Code is not available. Install and enable the Kimi Code extension to open a chat tab.');
    }
  }));
```

- [ ] **Step 4: Run the integration tests and verify they pass**

Run:

```bash
npm test -- src/extension.test.ts
```

Expected: all tests in `src/extension.test.ts` PASS, including both new command tests.

- [ ] **Step 5: Commit the tested command**

```bash
git add src/extension.test.ts src/extension.ts
git commit -m "feat: add Kimi open tab command"
```

### Task 2: Toolbar Button and Documentation

**Files:**
- Modify: `package.json`
- Modify: `README.md`

- [ ] **Step 1: Declare the command and editor-title button**

In `package.json`, add this second item to `contributes.commands`:

```json
      {
        "command": "claudeLimits.openKimiInTab",
        "title": "AI Limits: Open Kimi Code in New Tab",
        "icon": "$(claude-limits-kimi)"
      }
```

Add `menus` as a sibling of `commands` inside `contributes`:

```json
    "menus": {
      "editor/title": [
        {
          "command": "claudeLimits.openKimiInTab",
          "group": "navigation@1"
        }
      ]
    },
```

- [ ] **Step 2: Document the feature**

Add this bullet to `README.md` under `## Features`:

```markdown
- **Kimi chat shortcut** — click the Kimi icon in the editor title toolbar to open Kimi Code in a new tab
```

Add this row to the Commands table in `README.md`:

```markdown
| `AI Limits: Open Kimi Code in New Tab` | Open Kimi Code chat in a new editor tab |
```

After the Commands table, replace the existing command-availability paragraph with:

```markdown
The refresh command is available from the Command Palette and runs when any status bar indicator is clicked. The Kimi command is available from the Command Palette and the Kimi icon in the editor title toolbar; it requires the Kimi Code extension.
```

- [ ] **Step 3: Verify the manifest and documentation changes**

Run:

```bash
npm test
npm run compile
```

Expected: the complete test suite PASSes and TypeScript exits without errors.

- [ ] **Step 4: Commit the toolbar contribution**

```bash
git add package.json README.md
git commit -m "feat: add Kimi editor toolbar button"
```

### Task 3: Package and End-to-End Verification

**Files:**
- Generate: `dist/extension.js`
- Generate: `claude-limits-0.4.0.vsix`

- [ ] **Step 1: Build the installable extension**

Run:

```bash
npm run package
```

Expected: vsce reports that `claude-limits-0.4.0.vsix` was packaged successfully.

- [ ] **Step 2: Check the package contents**

Run:

```bash
unzip -l claude-limits-0.4.0.vsix
```

Expected: the archive contains `extension/package.json`, `extension/dist/extension.js`, and `extension/resources/service-icons.woff`; it does not contain `src/`, `docs/`, tests, or credential files.

- [ ] **Step 3: Install the local build for the requested scenario**

Run:

```bash
code --install-extension claude-limits-0.4.0.vsix --force
```

Expected: VS Code reports successful installation of `maslovserg.claude-limits`.

- [ ] **Step 4: Verify the visible behavior after reloading VS Code**

Open a text editor and confirm that the Kimi logo appears in the upper-right editor title toolbar. Click it and confirm that Kimi Code opens in a new editor tab in the current VS Code window. Click it again and confirm that behavior remains controlled by Kimi Code's native `kimi.openInTab` command.

- [ ] **Step 5: Check the final workspace**

Run:

```bash
git status --short
```

Expected: only intended implementation artifacts and pre-existing untracked files (`icon-original.png`, `icon_old.png`, and `tmp/`) are listed; no temporary logs or test-output files remain.
