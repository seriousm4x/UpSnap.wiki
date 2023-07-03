# First setup

After installing UpSnap you are prompted to create an admin user. Admin users have full control of everything.

After registering an admin, UpSnap will only show the login form. All further user management is done via [localhost:8090/_/](http://localhost:8090/_/).

When using the login form, make sure to toggle the switch if your user is an admin account.

| Register | Login |
| -------- | ----- |
| ![2023-03-10 21_54_32](https://user-images.githubusercontent.com/23456686/224426345-7bc03b30-167f-4414-bfe5-884c736bb097.png) | ![2023-03-10 22_08_42](https://user-images.githubusercontent.com/23456686/224428677-0a5c9eb8-a67e-4c64-b546-815a5585ea11.png) |

# Managing users

To create/change/delete users or admins, visit [localhost:8090/_/](http://localhost:8090/_/) and login with your admin account.

- To manage users, click the "Collections" icon on the left and select "users".
- To manage admins, click the "Settings" icon on the left and select "Admin".

# Who can access what?

Api permissions listed by user role:

| Api              | Unauthorized | Users | Admins |
| ---------------- | ------------ | ----- | ------ |
| List/Search Rule | ❌           | ✅    | ✅     |
| View Rule        | ❌           | ✅    | ✅     |
| Create Rule      | ❌           | ❌    | ✅     |
| Delete Rule      | ❌           | ❌    | ✅     |
| Manage Rule      | ❌           | ❌    | ✅     |
| Wake devices     | ❌           | ✅    | ✅     |
| Shutdown devices | ❌           | ✅    | ✅     |
| Scan network     | ❌           | ❌    | ✅     |

# Can authorization be disabled?

Up until version 3.0.6 there was no authorization. It is enabled by default since 3.1.0 and can not be disabled anymore.

Login tokens are valid for 14 days. If you open UpSnap within these 14 days, the access token gets refreshed for another 14 days.

You can uncrease the lifetime of access tokens in PocketBase's settings. Visit [http://localhost:8090/_/#/settings/tokens](http://localhost:8090/_/#/settings/tokens) and increase `Auth record authentication token duration (in seconds)` for user tokens and `Admins auth token duration (in seconds)` for admin tokens.

# Login via OIDC

Login via OIDC is now also possible. To do this, activate "OpenID Connect (oidc)" in the Pocketbase settings at http://127.0.0.1:8090/_/#/settings/auth-providers and fill in the necessary URLs. Now you can press the "Login with OIDC" button when logging in.

![Screenshot 2023-07-03 at 20-21-13 UpSnap](https://github.com/seriousm4x/UpSnap/assets/23456686/c5580b1f-2cdd-49b1-9366-44102ad7c640)