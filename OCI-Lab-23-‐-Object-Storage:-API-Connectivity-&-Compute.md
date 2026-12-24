### Overview

OCI Object Storage is designed to store unstructured data such as images, videos, analytics data, and backups, providing high durability, availability, and cost efficiency. Each piece of data is stored as an object, which includes the data itself, metadata, and a unique identifier, enabling efficient retrieval and management without the constraints of traditional file systems.


## Create Directory and Sample File

Firstly, create directory and add sample file in directory

Step 1 - Login to server and use command mkdir scripts to create directory. 
         To verify created directory, use lrth command.
         
<img width="707" height="254" alt="image" src="https://github.com/user-attachments/assets/aba98336-99b2-4b2e-a1f8-120a74accb96" />


Step 2 - Next Go to the directory by using command - cd scripts and create sample file by using command - touch sample.txt.
         To verify creation, use command - lrth and back to root by using command cd

         
<img width="612" height="172" alt="image" src="https://github.com/user-attachments/assets/c2541f46-b44c-4c46-828c-91ccaec109ef" />


## Create TAR Archive

Step 1: Create an archive of the scripts directory
        
        Command - tar -cvf scripts24112026.tar scripts

        The number 22112026 is used as a date reference in the filename, making it easier to recognize and manage archive files later.

        To verify creation, run lrth

<img width="669" height="174" alt="image" src="https://github.com/user-attachments/assets/1ce126d1-bec1-4421-bd1e-dec353007721" />


## Install Python 3

Python is required for OCI CLI installation.

Step 1 - Install Python

Run command - sudo dnf install python3

After download system ask - Is this ok [y/N]: type y to confirm 

<img width="1529" height="530" alt="image" src="https://github.com/user-attachments/assets/3f6ed82c-3587-4d2b-a176-35a1263c1421" />
<img width="1529" height="478" alt="image" src="https://github.com/user-attachments/assets/f8f4ec56-a45f-426b-8bb9-fc520811c39d" />


##  Install Python PIP

PIP is the Python package installer.

Step 1 - Install PIP

TO install Python PIP run below command -

sudo dnf install python3-pip

Step 2 - Confirm Installation 

To confirm installation type y and enter

<img width="1533" height="641" alt="image" src="https://github.com/user-attachments/assets/e3efaed5-8ee6-4703-90a1-62c7e7e7296a" />


## Install OCI CLI

OCI CLI allows interaction with OCI services through terminal commands.

Step 1 - Install or upgrade OCI CLI

To install or upgrade OCI CLI run below command

python3 -m pip install oci-cli --upgrade

wait to complete installation

<img width="1529" height="905" alt="image" src="https://github.com/user-attachments/assets/dd28ee52-693d-45ab-8493-1cf76508ab22" />
<img width="1526" height="954" alt="image" src="https://github.com/user-attachments/assets/2bbb8875-3f07-4e4d-84b0-6f16c9da6c46" />


## Verify OCI CLI Installation

After completing the installation, verify whether the OCI CLI is installed successfully.

Command - oci --version

<img width="421" height="72" alt="image" src="https://github.com/user-attachments/assets/2367b3a0-06e6-485e-a5d0-5599fd80be5f" />


## Configure OCI CLI

Step 1 - Start configuration

Since the configuration file does not exist, the CLI prompts to create a new configuration file.

Command -

oci os object put -bn <bucket-name> --file <object-name>

Enter Y

<img width="1485" height="449" alt="image" src="https://github.com/user-attachments/assets/dbd0f67c-9a23-45d4-a964-e25cacf8a34e" />

Step 2: Find Your User OCID

The configuration wizard will ask for your User OCID.

To locate it, follow these steps:

1. Open the OCI Console.
2. Click the Profile icon in the upper-right corner.
3. Select your username or email address from the menu.
4. Open your User Profile details.
5. Locate the OCID field.
6. Copy the User OCID.

<img width="1527" height="473" alt="image" src="https://github.com/user-attachments/assets/7a1c9df1-e28a-40a8-aca0-ce579172b69f" />
Paste the copied OCID into the terminal when requested.



Step 3: Find Your Tenancy OCID

Next, the configuration wizard will request your Tenancy OCID.

Follow these steps:

1. Open the OCI Console.
2. Click the Profile icon.
3. Select your Tenancy name from the menu.
4. Open the Tenancy Details page.
5. Locate the OCID field.
6. Copy the Tenancy OCID.

<img width="1529" height="428" alt="image" src="https://github.com/user-attachments/assets/2e3f214f-9a1e-42e2-817b-ba11828fa95b" />
Paste the copied Tenancy OCID into the terminal.

Step 4: Select Your OCI Region
The configuration wizard will ask you to specify your OCI region.

You can select the region by entering the corresponding number or manually typing the region identifier.

To identify your region:

* Open the OCI Console.
* Check the region name displayed in the navigation bar.
* Click the region dropdown.
* Select Manage Regions if you need to check the available regions.
* Identify your active region.

<img width="1533" height="542" alt="image" src="https://github.com/user-attachments/assets/6684fa9d-8a09-482d-8f44-ec10c516c593" />
Enter the appropriate region identifier in the configuration wizard.

Step 5: Enter configuration details

<img width="1535" height="444" alt="image" src="https://github.com/user-attachments/assets/0385743f-3d09-436e-a203-08645be4849b" />
<img width="1535" height="369" alt="image" src="https://github.com/user-attachments/assets/2f74c1da-1904-443a-b811-3638c2e958dd" />


Step 6: Generate API Signing RSA Keys

The configuration wizard will now ask whether you want to generate a new API Signing RSA Key Pair.

Enter: Y


The wizard will ask for the location where the keys should be stored.

Press Enter to accept the default location.

It will also request a name for the key files. You can press Enter to use the default name.

Next, it will ask for a passphrase to protect your private key.

If you do not want to configure a passphrase, enter: N/A


If prompted again for confirmation, enter the same value.

Security Note: A passphrase is recommended for better protection of the private key. Never share or upload your private key to GitHub.


Step 7: Verify the Configuration File

Once the configuration process is complete, OCI CLI creates the configuration file.

<img width="1530" height="821" alt="image" src="https://github.com/user-attachments/assets/9d7a7193-05b1-4634-b3f1-9402d64fe888" />

The configuration wizard generates:

* oci_api_key.pem – Private key.
* oci_api_key_public.pem – Public key.

The configuration file is also created.


Step 8 - Verify generated files

cd /home/opc/.oci
ls -lrth

<img width="702" height="124" alt="image" src="https://github.com/user-attachments/assets/e5c8fed0-66c3-4972-bf31-207389c1904b" />

Expected files:

* oci_api_key.pem
* oci_api_key_public.pem
* config


Step 9 - View configuration

Run Command -

cat config

<img width="917" height="153" alt="image" src="https://github.com/user-attachments/assets/48755487-46d1-4abf-b5e7-2244fd436576" />

The configuration file contains:

* User OCID.
* Tenancy OCID.
* API key fingerprint.
* Region.
* Private key file path.


## Register API Public Key in OCI Console

The generated public key must be registered with the OCI user.

Step 1: Navigate to Identity

Open OCI Console.

Navigate to:

Identity & Security → Identity → Domains → Default

<img width="1529" height="512" alt="image" src="https://github.com/user-attachments/assets/adcb51e2-6254-45dd-b10b-841291baef89" />


Step 2: Open the user account

Under User management, select your OCI user.

<img width="1529" height="865" alt="image" src="https://github.com/user-attachments/assets/d83ec5ed-fae6-482f-b12b-c842530030a5" />


Step 3: Navigate to API Keys

Click the API Keys tab - Click Add API Key 

<img width="1534" height="437" alt="image" src="https://github.com/user-attachments/assets/5788c0d9-f3d7-40fd-a4d1-209947fc6f35" />


Step 4: Select public key option

Choose: Paste a public key

<img width="1536" height="537" alt="image" src="https://github.com/user-attachments/assets/cba2050e-0be8-4e4e-81d4-39d49718f286" />


Step 5: Copy the public key

On the Compute instance, execute command 

cat oci_api_key_public.pem

<img width="987" height="202" alt="image" src="https://github.com/user-attachments/assets/7d8bc075-fd72-4f79-9801-2ba97aae70c4" />


Copy the entire public key, including:

-----BEGIN PUBLIC KEY-----
and

-----END PUBLIC KEY-----
Paste the key into the OCI Console.

Click Add.

<img width="1217" height="797" alt="image" src="https://github.com/user-attachments/assets/04200df8-d559-4216-89e4-e9ee49078ae8" />


Step 6: Verify registration

OCI displays the configuration file preview containing the API key fingerprint.

A success notification confirms that the API key has been registered.

<img width="1216" height="812" alt="image" src="https://github.com/user-attachments/assets/3ab9aaba-2f08-4ac9-b4cf-ab92b777d089" />


## Update OCI CLI Configuration

Step 1: Navigate to OCI configuration directory

Run command - cd /home/opc/.oci

Step 2: Open configuration file

Run command - vi config

Verify the configuration structure:

<img width="922" height="103" alt="Screenshot 2026-12-24 010105" src="https://github.com/user-attachments/assets/4df8b8df-2629-410d-ab25-c166f13a3af7" />


## Upload TAR Archive to Object Storage

Once OCI CLI authentication is configured, upload the archive to the Object Storage bucket.

Step 1: Execute upload command

Run command - oci os object put -bn sample-bucket --file scripts24112026.tar

<img width="723" height="244" alt="image" src="https://github.com/user-attachments/assets/c9c5fc54-5335-464e-9c08-7373ba653d15" />

The upload operation completes successfully.


## Verify Object in OCI Console

Check Object in OCI Console

Step 1: Navigate to Object Storage

Navigate to:

Storage → Object Storage & Archive Storage → Buckets

<img width="1527" height="454" alt="image" src="https://github.com/user-attachments/assets/e78dbf39-ad31-455f-8add-e549ca181f64" />


Step 2: Open the bucket

Open created sample-bucket

<img width="1527" height="442" alt="image" src="https://github.com/user-attachments/assets/04431fe9-58c2-4d90-85ee-310d86b48f3d" />


Step 3: Verify uploaded object

Navigate to Objects - Open the Objects tab - You can see uploaded object - scripts24112026.tar


<img width="1535" height="769" alt="image" src="https://github.com/user-attachments/assets/efa56a85-d75c-4c1a-aa68-e597058d5277" />

