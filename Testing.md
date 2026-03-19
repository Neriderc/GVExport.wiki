I have replaced automated testing in Cypress with new tests in Playwright that cover the same things and much more. These tests are [committed to the repo](https://github.com/Neriderc/GVExport/tree/main/playwright) under `playwright`.

Instructions for Linux, may be similar for other operating systems. This is the general idea but has not been tested to ensure it's correct.

1. After cloning the repo, go to the playwright directory: `cd playwright`
2. Install playwright with `npx playwright install --with-deps`
3. You might need to run `npm install -D @playwright/test@latest` first.
4. Copy `.env.example` to `.env` and add credentials for an admin account and multiple user accounts. Multiple are needed as many tests run in parallel. You can add more than the number listed in the example.
4. You can start the UI with `npx playwright test --ui`
5. Run the tests in the UI.

Notes:
- Requires pretty URLs to be enabled
- The tests are split into three projects, Admin, Guest, and User.
- Use the filters. Run the admin tests on their own first, as they mess with settings that affect everything else. Then you can run Guest (logged out) and User (logged in) all together.
- Some flakiness is expected, some tests may need to be rerun. This tends to be due to the flaky application not the tests.
 