| Command                     | Target                                                                                                            | Value                                   |
| :-------------------------- | :---------------------------------------------------------------------------------------------------------------- | :-------------------------------------- |
| echo                        | [Setup] Variabel uji. passwordLama = password admin pelita saat ini (generated). Ubah di baris store bila berbeda |                                         |
| store                       | tenant@gmail.com                                                                                                  | emailPelita                             |
| store                       | Test@12345                                                                                                        | passwordLama                            |
| store                       | Baru12345                                                                                                         | passwordBaru                            |
| store                       | Baru123                                                                                                           | passwordPendek                          |
| store                       | Beda12345                                                                                                         | confirmBeda                             |
| store                       | Salah123!                                                                                                         | passwordSalah                           |
| store                       | sekolah1                                                                                                          | subdomainTenant                         |
| echo                        | [Precondition] Login admin pelita dengan password lama                                                            |                                         |
| open                        | http://readsphere.com:8000/logout                                                                                 |                                         |
| open                        | http://readsphere.com:8000/login                                                                                  |                                         |
| assertLocation              | glob:http://readsphere.com*/login                                                                                 |                                         |
| assertTextNotPresent        | SQLSTATE                                                                                                          |                                         |
| assertElementPresent        | id=email                                                                                                          |                                         |
| type                        | id=email                                                                                                          | ${emailPelita}                          |
| type                        | id=password                                                                                                       | ${passwordLama}                         |
| clickAndWait                | xpath=//button[normalize-space()='Sign in']                                                                       |                                         |
| pause                       | 2000                                                                                                              |                                         |
| storeLocation               | urlSetelahLogin                                                                                                   |                                         |
| echo                        | URL setelah login: ${urlSetelahLogin}                                                                             |                                         |
| assertLocation              | glob:*/admin/dashboard                                                                                            |                                         |
| open                        | http://${subdomainTenant}.readsphere.com:8000/admin/settings                                                      |                                         |
| assertLocation              | glob:*/admin/settings                                                                                             |                                         |
| assertTextNotPresent        | SQLSTATE                                                                                                          |                                         |
| assertElementPresent        | id=current_password                                                                                               |                                         |
| assertElementPresent        | id=new_password                                                                                                   |                                         |
| assertElementPresent        | id=confirm_password                                                                                               |                                         |
| echo                        | [Langkah 2-3] current = password lama, new = Baru12345, confirm = Baru12345 -> flash sukses                       |                                         |
| type                        | id=current_password                                                                                               | ${passwordLama}                         |
| type                        | id=new_password                                                                                                   | ${passwordBaru}                         |
| type                        | id=confirm_password                                                                                               | ${passwordBaru}                         |
| click                       | css=#changePasswordForm button[type='submit']                                                                     |                                         |
| waitForElementPresent       | id=toast-success                                                                                                  |                                         |
| assertText                  | css=#toast-success .ms-3                                                                                          | Password changed successfully.          |
| captureEntirePageScreenshot | S5-B1-3-flash-sukses.png                                                                                          |                                         |
| echo                        | [Langkah 4] Logout, login dengan password baru -> sukses                                                          |                                         |
| open                        | http://readsphere.com:8000/logout                                                                                 |                                         |
| open                        | http://readsphere.com:8000/login                                                                                  |                                         |
| assertLocation              | glob:http://readsphere.com*/login                                                                                 |                                         |
| assertTextNotPresent        | SQLSTATE                                                                                                          |                                         |
| assertElementPresent        | id=email                                                                                                          |                                         |
| type                        | id=email                                                                                                          | ${emailPelita}                          |
| type                        | id=password                                                                                                       | ${passwordBaru}                         |
| clickAndWait                | xpath=//button[normalize-space()='Sign in']                                                                       |                                         |
| pause                       | 2000                                                                                                              |                                         |
| storeLocation               | urlSetelahLogin                                                                                                   |                                         |
| echo                        | URL setelah login: ${urlSetelahLogin}                                                                             |                                         |
| assertLocation              | glob:*/admin/dashboard                                                                                            |                                         |
| echo                        | [Langkah 5] Logout, login dengan password lama -> ditolak                                                         |                                         |
| open                        | http://readsphere.com:8000/logout                                                                                 |                                         |
| open                        | http://readsphere.com:8000/login                                                                                  |                                         |
| assertLocation              | glob:http://readsphere.com*/login                                                                                 |                                         |
| assertTextNotPresent        | SQLSTATE                                                                                                          |                                         |
| assertElementPresent        | id=email                                                                                                          |                                         |
| type                        | id=email                                                                                                          | ${emailPelita}                          |
| type                        | id=password                                                                                                       | ${passwordLama}                         |
| click                       | xpath=//button[normalize-space()='Sign in']                                                                       |                                         |
| waitForElementPresent       | id=toast-danger-0                                                                                                 |                                         |
| assertLocation              | glob:http://readsphere.com*/login                                                                                 |                                         |
| assertText                  | css=#toast-danger-0 .ms-3                                                                                         | Invalid credentials.                    |
| captureEntirePageScreenshot | S5-B1-5-password-lama-ditolak.png                                                                                 |                                         |
| echo                        | [Langkah 6] Login dengan password baru untuk sub-run negatif                                                      |                                         |
| open                        | http://readsphere.com:8000/logout                                                                                 |                                         |
| open                        | http://readsphere.com:8000/login                                                                                  |                                         |
| assertLocation              | glob:http://readsphere.com*/login                                                                                 |                                         |
| assertTextNotPresent        | SQLSTATE                                                                                                          |                                         |
| assertElementPresent        | id=email                                                                                                          |                                         |
| type                        | id=email                                                                                                          | ${emailPelita}                          |
| type                        | id=password                                                                                                       | ${passwordBaru}                         |
| clickAndWait                | xpath=//button[normalize-space()='Sign in']                                                                       |                                         |
| pause                       | 2000                                                                                                              |                                         |
| storeLocation               | urlSetelahLogin                                                                                                   |                                         |
| echo                        | URL setelah login: ${urlSetelahLogin}                                                                             |                                         |
| assertLocation              | glob:*/admin/dashboard                                                                                            |                                         |
| echo                        | [Sub-run a] confirm beda -> JS 'Passwords do not match.', request tidak terkirim                                  |                                         |
| open                        | http://${subdomainTenant}.readsphere.com:8000/admin/settings                                                      |                                         |
| assertLocation              | glob:*/admin/settings                                                                                             |                                         |
| assertTextNotPresent        | SQLSTATE                                                                                                          |                                         |
| assertElementPresent        | id=current_password                                                                                               |                                         |
| assertElementPresent        | id=new_password                                                                                                   |                                         |
| assertElementPresent        | id=confirm_password                                                                                               |                                         |
| type                        | id=current_password                                                                                               | ${passwordBaru}                         |
| type                        | id=new_password                                                                                                   | ${passwordBaru}                         |
| type                        | id=confirm_password                                                                                               | ${confirmBeda}                          |
| runScript                   | window.__tcMarker = 'S5-B1-a';                                                                                    |                                         |
| click                       | css=#changePasswordForm button[type='submit']                                                                     |                                         |
| assertEval                  | window.document.getElementById('passwordError').classList.contains('hidden')                                      | FALSE                                   |
| assertEval                  | window.document.getElementById('passwordError').textContent                                                       | Passwords do not match.                 |
| assertEval                  | window.__tcMarker                                                                                                 | S5-B1-a                                 |
| assertLocation              | glob:*/admin/settings                                                                                             |                                         |
| captureEntirePageScreenshot | S5-B1-6a-confirm-beda.png                                                                                         |                                         |
| echo                        | [Sub-run b] current salah -> 'Current password is incorrect.'                                                     |                                         |
| open                        | http://${subdomainTenant}.readsphere.com:8000/admin/settings                                                      |                                         |
| assertLocation              | glob:*/admin/settings                                                                                             |                                         |
| assertTextNotPresent        | SQLSTATE                                                                                                          |                                         |
| assertElementPresent        | id=current_password                                                                                               |                                         |
| assertElementPresent        | id=new_password                                                                                                   |                                         |
| assertElementPresent        | id=confirm_password                                                                                               |                                         |
| type                        | id=current_password                                                                                               | ${passwordSalah}                        |
| type                        | id=new_password                                                                                                   | ${passwordBaru}                         |
| type                        | id=confirm_password                                                                                               | ${passwordBaru}                         |
| click                       | css=#changePasswordForm button[type='submit']                                                                     |                                         |
| waitForElementPresent       | id=toast-danger-0                                                                                                 |                                         |
| assertText                  | css=#toast-danger-0 .ms-3                                                                                         | Current password is incorrect.          |
| captureEntirePageScreenshot | S5-B1-6b-current-salah.png                                                                                        |                                         |
| echo                        | [Sub-run c] new 7 karakter (Baru123) -> error minimal 8 karakter, request tidak terkirim                          |                                         |
| open                        | http://${subdomainTenant}.readsphere.com:8000/admin/settings                                                      |                                         |
| assertLocation              | glob:*/admin/settings                                                                                             |                                         |
| assertTextNotPresent        | SQLSTATE                                                                                                          |                                         |
| assertElementPresent        | id=current_password                                                                                               |                                         |
| assertElementPresent        | id=new_password                                                                                                   |                                         |
| assertElementPresent        | id=confirm_password                                                                                               |                                         |
| type                        | id=current_password                                                                                               | ${passwordBaru}                         |
| type                        | id=new_password                                                                                                   | ${passwordPendek}                       |
| type                        | id=confirm_password                                                                                               | ${passwordPendek}                       |
| runScript                   | window.__tcMarker = 'S5-B1-c';                                                                                    |                                         |
| click                       | css=#changePasswordForm button[type='submit']                                                                     |                                         |
| assertEval                  | window.document.getElementById('passwordError').classList.contains('hidden')                                      | FALSE                                   |
| assertEval                  | window.document.getElementById('passwordError').textContent                                                       | Password must be at least 8 characters. |
| assertEval                  | window.__tcMarker                                                                                                 | S5-B1-c                                 |
| assertLocation              | glob:*/admin/settings                                                                                             |                                         |
| captureEntirePageScreenshot | S5-B1-6c-new-7-karakter.png                                                                                       |                                         |
| echo                        | [Langkah 7] Restore password ke nilai semula (ganti password lagi)                                                |                                         |
| open                        | http://${subdomainTenant}.readsphere.com:8000/admin/settings                                                      |                                         |
| assertLocation              | glob:*/admin/settings                                                                                             |                                         |
| assertTextNotPresent        | SQLSTATE                                                                                                          |                                         |
| assertElementPresent        | id=current_password                                                                                               |                                         |
| assertElementPresent        | id=new_password                                                                                                   |                                         |
| assertElementPresent        | id=confirm_password                                                                                               |                                         |
| type                        | id=current_password                                                                                               | ${passwordBaru}                         |
| type                        | id=new_password                                                                                                   | ${passwordLama}                         |
| type                        | id=confirm_password                                                                                               | ${passwordLama}                         |
| click                       | css=#changePasswordForm button[type='submit']                                                                     |                                         |
| waitForElementPresent       | id=toast-success                                                                                                  |                                         |
| assertText                  | css=#toast-success .ms-3                                                                                          | Password changed successfully.          |
| captureEntirePageScreenshot | S5-B1-7-restore.png                                                                                               |                                         |
| echo                        | [Verifikasi restore] Login dengan password semula -> sukses                                                       |                                         |
| open                        | http://readsphere.com:8000/logout                                                                                 |                                         |
| open                        | http://readsphere.com:8000/login                                                                                  |                                         |
| assertLocation              | glob:http://readsphere.com*/login                                                                                 |                                         |
| assertTextNotPresent        | SQLSTATE                                                                                                          |                                         |
| assertElementPresent        | id=email                                                                                                          |                                         |
| type                        | id=email                                                                                                          | ${emailPelita}                          |
| type                        | id=password                                                                                                       | ${passwordLama}                         |
| clickAndWait                | xpath=//button[normalize-space()='Sign in']                                                                       |                                         |
| pause                       | 2000                                                                                                              |                                         |
| storeLocation               | urlSetelahLogin                                                                                                   |                                         |
| echo                        | URL setelah login: ${urlSetelahLogin}                                                                             |                                         |
| assertLocation              | glob:*/admin/dashboard                                                                                            |                                         |
