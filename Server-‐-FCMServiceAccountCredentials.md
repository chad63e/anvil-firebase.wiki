# FCMServiceAccountCredentials

## Table of Contents
- [**Class Description**](#class-description)
- [**Attributes**](#attributes)
- [**Public Methods**](#public-methods)
- [**Obtaining Firebase Service Account Credentials**](#obtaining-firebase-service-account-credentials)
- [**Storing Credentials in Anvil Secrets**](#storing-credentials-in-anvil-secrets)
- [**Code Examples**](#code-examples)

## Class Description
The `FCMServiceAccountCredentials` class handles the credentials for a Firebase Cloud Messaging (FCM) service account, providing methods to manage these credentials effectively in Python applications.

## Attributes

The `FCMServiceAccountCredentials` class contains several attributes that are essential for Firebase operations. These attributes represent the details of a Firebase Cloud Messaging (FCM) service account:

1. **`type`**:
   - Type of the service account (usually `'service_account'`).

2. **`project_id`**:
   - The unique identifier of the Firebase project associated with the service account.

3. **`private_key_id`**:
   - The identifier of the private key assigned to the service account.

4. **`private_key`**:
   - The private key of the service account, crucial for authentication and secure operations.

5. **`client_email`**:
   - The email address associated with the service account, used for identification and communication purposes.

6. **`client_id`**:
   - The unique identifier of the client (application or entity) that uses the service account.

7. **`auth_uri`**:
   - The URI for authentication processes, typically used in OAuth 2.0 flows.

8. **`token_uri`**:
   - The URI for obtaining access tokens, an essential part of the OAuth 2.0 framework and authentication.

9. **`auth_provider_x509_cert_url`**:
   - The URL of the authentication provider's x509 certificate, used for security and encryption purposes.

10. **`client_x509_cert_url`**:
    - The URL of the client's x509 certificate, which is part of the security infrastructure for authenticating the client.

11. **`universe_domain`** (if applicable):
    - This attribute specifies the domain of the universe associated with the service account, applicable in specific Firebase configurations.

Each of these attributes plays a vital role in setting up and utilizing the Firebase service account, ensuring secure and authenticated access to Firebase services.

## Public Methods

The `FCMServiceAccountCredentials` class includes several public methods that provide functionality for handling service account credentials in various scenarios:

1. **`to_dict() -> dict`**
   - **Description**: Converts the service account credentials into a dictionary format. This method is particularly useful when you need to pass the credentials to a Firebase SDK or other libraries that require a dictionary format.
   - **Returns**: A dictionary containing all the service account attributes.

2. **`get_temp_file_path() -> str`**
   - **Description**: Creates a temporary JSON file containing the service account credentials and returns the file path. This method is useful when an API or SDK requires a file path for the credentials, rather than directly passing the credentials as a dictionary or string.
   - **Returns**: A string representing the file path of the temporary JSON file.
   - **Exceptions**: 
     - Raises `ValueError` if the credentials cannot be converted into a JSON string.
     - Raises `Exception` for errors encountered while creating the temporary file.

3. **`from_json_string(json_string) -> "FCMServiceAccountCredentials"`**
   - **Description**: Instantiates the `FCMServiceAccountCredentials` class from a JSON string. This method is particularly useful when retrieving the credentials from a storage medium where they are stored as a string (like Anvil Secrets or environment variables).
   - **Parameters**:
     - `json_string (str)`: A string representation of the service account credentials in JSON format.
   - **Returns**: An instance of `FCMServiceAccountCredentials` initialized with the provided JSON string.
   - **Exceptions**:
     - Raises `ValueError` if the provided string is not a valid JSON format.
     - Raises `Exception` for other errors during the creation of the instance.

Each of these methods enhances the flexibility and usability of the `FCMServiceAccountCredentials` class, allowing for efficient management and utilization of Firebase service account credentials in different application contexts.

## Obtaining Firebase Service Account Credentials

To obtain the Firebase Service Account credentials, which are essential for server-side Firebase operations, you need to download the JSON file containing these credentials from the Firebase Console. Here is a detailed step-by-step guide to help you through this process:

### Step 1: Access Firebase Console
1. Go to the [Firebase Console](https://console.firebase.google.com/).
2. Sign in with your Google account if you're not already logged in.

### Step 2: Select Your Project
1. In the Firebase Console, you'll see a list of your Firebase projects.
2. Select the project for which you need the service account credentials.

### Step 3: Navigate to Project Settings
1. Click on the gear icon (⚙️) next to "Project Overview" on the left sidebar.
2. Select "Project settings" from the dropdown menu.

### Step 4: Go to the Service Accounts Tab
1. In the Project Settings, find and click on the "Service accounts" tab.

### Step 5: Generate New Private Key
1. In the Service Accounts tab, you will find a section titled "Firebase Admin SDK".
2. Click on the "Generate new private key" button at the bottom of this section.
3. A confirmation dialog will appear, warning you to keep the private key confidential. Click "Generate key" to proceed.
4. A JSON file containing your service account credentials will be downloaded to your computer.

### Step 6: Secure Your Private Key
- **Important**: The downloaded JSON file is highly sensitive as it gives privileged access to your Firebase project. Keep it secure and never expose it in your client-side code.

### Additional Resources
- For more information on Firebase Admin SDK and service accounts, you can visit the [Firebase Admin SDK documentation](https://firebase.google.com/docs/admin/setup).
- If you're not familiar with Firebase service accounts or need more details about Firebase project setup, the [Firebase documentation](https://firebase.google.com/docs) provides comprehensive guides and tutorials.

By following these steps, you'll successfully obtain your Firebase Service Account credentials, which you can then use in server-side operations or integrate into your application using the `FCMServiceAccountCredentials` class.

## Storing Credentials in Anvil Secrets
Storing your Firebase Service Account credentials in Anvil's encrypted Secrets is a secure and convenient way to manage sensitive information. This approach ensures that your credentials are not exposed in your source code and provides a centralized location for managing them.

### Advantages
- **Security**: Keeps sensitive data out of the source code, reducing the risk of accidental exposure.
- **Central Management**: Offers a single place to update credentials without altering the codebase.
- **Ease of Access**: Streamlines access to credentials across various parts of the application.

## Code Examples: 
### Using FCMServiceAccountCredentials with Anvil Secrets

The `FCMServiceAccountCredentials` class can be used in conjunction with Anvil Secrets to securely manage and store Firebase service account credentials. Here's how you can save, retrieve, and utilize these credentials in your Anvil application:

#### Retrieving Credentials from Anvil Secrets
```python
import anvil.secrets
from Firebase.client import FCMServiceAccountCredentials

# Retrieve credentials JSON string from Anvil Secrets
json_credentials = anvil.secrets.get_secret("YOUR_SECRET_KEY")

# Convert JSON string to FCMServiceAccountCredentials instance
fcm_credentials = FCMServiceAccountCredentials.from_json_string(json_credentials)
```
