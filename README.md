[README.md](https://github.com/user-attachments/files/29133463/README.md)
# Encrypting-data-with-aws-kms
Implementation of encryption-at-rest, key management, and least-privilege access controls using AWS KMS and DynamoDB.

# Encrypt Data with AWS KMS

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-security-kms)

**Author:** xerox.freak@outlook.com  
**Email:** xerox.freak@outlook.com
#Key Technologies
- AWS Key Management Service (KMS)
- Amazon DynamoDB
- AWS IAM
---

![Image](http://learn.nextwork.org/grateful_beige_loyal_rhinoceros/uploads/aws-security-kms_w0x1y2z3)

---

## Introducing Today's Project!

In this project, I will demonstrate data encryption with AWS KMS. The goal is to secure sensitive data at all stages such in Data at rest, Data in use and Data in Transit.

### Tools and concepts

Services I used include AWS Key Management Service(KMS), Amazon DynamoDB, AWS IAM management,  Key concepts I learnt include encryption, decryption, kms key user management, DynamoDB Table's creation, assigning encryption key, data population, KMS keys lifecycle management and user lifecycle management'.

### Project reflection

This project took me approximately 2 hours The most challenging part was understanding the IAM Admin user privileges definition. It was most rewarding to test out and simulate the policies for the IAM users.

I chose to do this project today because I wanted to learn the AWS KMS. Something that would make learning with NextWork even better is Guidance access- documented and video based.

---

## Encryption and KMS

Encryption is the process of translating the plain data in to cipher text using Encryption Keys and suited algorithms. Companies and developers do this to protect sensitive or confidential data. Encryption keys are just like cipher text which contains logical values for Algorithm for transforming the plain data.

AWS KMS is a secure valult for encryption keys. Key management systems are important because it helps manage all your encryption keys, like what it encrypts or who has access, in one place. 

Encryption keys are broadly categorized as Symmetric or Asymmetric Keys. I set up a Symmetric key because Symmetric encryption use a single encryption key to both lock (encrypt) and unlock (decrypt) your data. They are generally faster and more efficient for encrypting large amounts of data, in our case, with DynamoDB table.

![Image](http://learn.nextwork.org/grateful_beige_loyal_rhinoceros/uploads/aws-security-kms_a2b3c4d5)

---

## Encrypting Data

My encryption key will safeguard data in DynamoDB, which is important to prevent unauthorized access. The encryption is CMK, hereby controls are extended.

The different encryption options in DynamoDB include AWS Managed Key, AWS Owned Key and Customer Managed Key. Their differences are based on ownership, management and storage. I selected Customer managed key here because, the key is stored in my account and managed by me. AWS KMS charges apply.

![Image](http://learn.nextwork.org/grateful_beige_loyal_rhinoceros/uploads/aws-security-kms_q8r9s0t1)

---

## Data Visibility

Rather than controlling who has access to the key, KMS manages user permissions by only those with the right permissions can use it to do specific actions like encryption or decryption.

Despite encrypting my DynamoDB table, I could still see the table's items because the user is authorized (involved) holds the permissions to access, ceate, list, etc. DynamoDB uses transparent data encryption, which means the data is secure at rest, yet still accessible for usage by the users which are authorized and holds relevant permissions to data.

![Image](http://learn.nextwork.org/grateful_beige_loyal_rhinoceros/uploads/aws-security-kms_c0d1e2f3)

---

## Denying Access

I configured a new IAM user to validate the encryption method applied over the DynamoDB Table. The permission policies I granted this user are restricted to AmazonDynamoDBFullAccess but not to AWS KMS. This will help keep the test user from accessing the data within the database that is encrypted by the IAM Admin user.

After accessing the DynamoDB table as the test user, I encountered that the Database Table: nextwork-kms-table is accessible but under the Explore Items section data populated earlier is not visible. This is because we supplied it earlier with an Encryption Key generated in AWS KMS. This confirmed that the error generated stated: "You don't have permission to kms:Decrypt", which is true.

![Image](http://learn.nextwork.org/grateful_beige_loyal_rhinoceros/uploads/aws-security-kms_w0x1y2z3)

---

## EXTRA: Granting Access

To let my test user use the encryption key, I added the test  user under the KMS >Customer managed keys> Key Users, which grants the right for kms:Encrypt",
        "kms:Decrypt",
        "kms:ReEncrypt*",
        "kms:GenerateDataKey*",
        "kms:DescribeKey.
My key's policy was updated to further allowing the user to access the encrypted data and further view by the decryption key.

Using the test user, I retried to view the data under the DynamoDB table: nextwork-kms-table. I observed the data is now visible, which confirmed that the test user now have the permissions to decrypt the data which was once encrypted by the IAM Admin user.

Encryption secures data instead of just securing the resource or service. I could combine encryption with access control to improve the overall security posture and create safeguarding rule, which in turn should be used by organizations to prevent data breach.

![Image](http://learn.nextwork.org/grateful_beige_loyal_rhinoceros/uploads/aws-security-kms_feffb2fb8)

---

---
