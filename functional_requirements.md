# Mealchemy

## Functional Requirements

#### R1: Registration and Login

- **R1.1** The system shall allow users to sign up for an account.
    - R1.1.1 Users should be able to signup with an email address and password. 
- **R1.2** The system shall allow users to log into their account.
   - R1.1.2 Users should be able to log into their account with their email address and password.

---

#### R2: User Profile and Preference Management

- **R2.1** The system shall allow users to store and update their profile details.
    - R2.1.1 Set their display name. 
    - R2.1.2 Set their profile picture.
    - R2.1.3 Set their preferred unit of measurement (imperial or metric).
    - R2.1.4 Set the cooking equipment they have availiable to them.
    - R2.1.5 Set their preffered font size.

- **R2.2** The system shall allow users to store and update their preferences.
   - R2.2.1 Set their dietary restrictions.
   - R2.2.2 Set their allegergy constraints.
   - R2.2.3 Set their common disliked ingredients.
   - R2.2.4 Set their flavour profile.

---

#### R3: Vault Creation and Management

- **R3.1** The system shall have a global recipe vault.
   - R3.1.1 The system shall allow users to publish standardised recipes to the global vault.

- **R3.2** The system shall allow users to have 2 addtional types of recipe vaults.
    - R3.2.1 Private Vault
      - R3.2.1.1 The system shall assign a private vault to a user upon account creation.
      - R3.2.1.2 The system shall allow users to upload and edit personal recipes to their private vault, using a standardised template.
      - R3.2.1.3 The system shall allow users to create custom recipe folders within their private vault.

   - R3.2.2 Shared Vault
      - R3.2.2.1 The system shall allow users to created shared vaults and add other users to these vault.
      - R3.2.2.2 The system shall allow users to create custom recipe folders within the shared vault.
      - R3.2.2.3 The system shall allow vault members to upload and edit recipes within the shared vault.
      - R3.2.2.4 The system shall assign an admin role to the creator of the vault.
         - R3.2.2.4.1 The system shall allow admins to add and remove vault members.


Note to change, should the recipe and ingredient storage be in a separate FR

---