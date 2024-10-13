**Task:** Create a new directory and assign the appropriate permissions to meet information security requirements.

**Skills Learned:**

* Linux
* Access Control

# Creating the directory

The first step is to create a new child directory called "ePortfolio" in our "Documents" folder. To do this, we can navigate to the "Documents" folder using the `cd Documents` command. Then create the child directory using the `mkdir ePortfolio` command.

![chmod 1](https://github.com/user-attachments/assets/65cfa026-f62e-4b0f-ba0d-55f56bd32b68)

Using the `ls -al` command, we can verify the directory has been created successfully. Additionally, we see the default permissions of **rwxrwxr-x** have been applied. This tells us that users and groups have read, write, and execute rights, and owners have read and execute rights.

![chmod 2](https://github.com/user-attachments/assets/75c90b9a-d073-4c10-aeb2-8e0a13d4a956)

# Modify directory permissions

In this scenario, it has been determined that the newly created directory should have the following permissions applied:

* **Users:** read-only rights
* **Groups:** read-only rights
* **Owners:** read, write, and execute rights

To modify the directory's permissions, the following commands are used:

* `chmod u-wx ePortfolio`
* `chmod g-wx ePortfolio`
* `chmod o+w ePortfolio`

![chmod 3](https://github.com/user-attachments/assets/42539a83-3e98-438f-90c0-0961abfe0eb6)

![chmod 4](https://github.com/user-attachments/assets/992f301f-591d-43c9-8282-9a4853903c9a)

![chmod 5](https://github.com/user-attachments/assets/43e9c9c3-2442-4e07-bc7c-4bbc5ccd9f67)

# Verify correct permissions are set

Now that we have modified the security permissions, it is a good idea to verify the changes have been applied correctly. To do so, we can use the `ls -al` command.

![chmod 6](https://github.com/user-attachments/assets/bca24717-e455-47f4-a99e-ea47fd3b0ef9)

We can now confirm the appropriate permissions are set for this directory.

# Conclusion

Access control is crucial to upholding the confidentiality, integrity, and availability of organizations' data. While there are many types of access control models, it is important to incorporate a diverse set of control models to maximize the balance between security posture and user convenience.