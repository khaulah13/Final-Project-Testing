| Command              | Target                                                           | Value                 |
| :------------------- | :--------------------------------------------------------------- | :-------------------- |
| echo                 | [Precondition] Logout, lalu buka /login pusat                    |                       |
| open                 | /logout                                                          |                       |
| open                 | /login                                                           |                       |
| assertLocation       | glob:*/login                                                     |                       |
| echo                 | [R1] email kosong, password kosong                               |                       |
| assertElementPresent | id=email                                                         |                       |
| assertElementPresent | id=password                                                      |                       |
| runScript            | window.__tcMarker = 'S2-B2-R1';                                  |                       |
| click                | xpath=//button[normalize-space()='Sign in']                      |                       |
| assertEval           | window.document.getElementById('email').validity.valueMissing    | TRUE                  |
| assertEval           | window.document.getElementById('password').validity.valueMissing | TRUE                  |
| storeEval            | window.document.getElementById('email').validationMessage        | tooltipR1             |
| echo                 | [R1] Tooltip browser: ${tooltipR1}                               |                       |
| assertEval           | window.__tcMarker                                                | S2-B2-R1              |
| assertLocation       | glob:*/login                                                     |                       |
| echo                 | [R2] email saja, password kosong                                 |                       |
| open                 | /login                                                           |                       |
| runScript            | window.__tcMarker = 'S2-B2-R2';                                  |                       |
| type                 | id=email                                                         | qa.tester@example.com |
| click                | xpath=//button[normalize-space()='Sign in']                      |                       |
| assertEval           | window.document.getElementById('email').validity.valid           | TRUE                  |
| assertEval           | window.document.getElementById('password').validity.valueMissing | TRUE                  |
| storeEval            | window.document.getElementById('password').validationMessage     | tooltipR2             |
| echo                 | [R2] Tooltip browser: ${tooltipR2}                               |                       |
| assertValue          | id=email                                                         | qa.tester@example.com |
| assertEval           | window.__tcMarker                                                | S2-B2-R2              |
| assertLocation       | glob:*/login                                                     |                       |
| echo                 | [R3] password saja, email kosong                                 |                       |
| open                 | /login                                                           |                       |
| runScript            | window.__tcMarker = 'S2-B2-R3';                                  |                       |
| type                 | id=password                                                      | Test@12345            |
| click                | xpath=//button[normalize-space()='Sign in']                      |                       |
| assertEval           | window.document.getElementById('email').validity.valueMissing    | TRUE                  |
| assertEval           | window.document.getElementById('password').validity.valid        | TRUE                  |
| storeEval            | window.document.getElementById('email').validationMessage        | tooltipR3             |
| echo                 | [R3] Tooltip browser: ${tooltipR3}                               |                       |
| assertValue          | id=password                                                      | Test@12345            |
| assertEval           | window.__tcMarker                                                | S2-B2-R3              |
| assertLocation       | glob:*/login                                                     |                       |
