### Q: How can I use Alterix?

A: To use Alterix, follow these steps:
- Obtain Sigma rules and a configuration file for CRYPTTECH's SIEM product.
- Use the following command to convert Sigma rules to the query language of CRYPTTECH's SIEM product:
  
  ```alterix -filepath <path-to-rules> -config <path-to-config> [-json] [-output <output-directory>]```

- The `filepath` flag specifies the location of the Sigma rules. This can be a file or directory path.
- The `config` flag specifies the location of the configuration file for CRYPTTECH's SIEM product.
- The `json` flag indicates that the output should be in JSON format.
- The `output` flag specifies the directory where the output files should be written.
- If the `json` flag is provided, Alterix will convert the Sigma rules to JSON format. If the `output` flag is provided, Alterix will save the output files to the specified directory. If neither flag is provided, the output will be displayed in the console.

### Q: How can I compile Alterix from source?

A: To compile Alterix from source, follow the steps below:

1. Make sure you have Go installed on your system. You can download and install Go from the official website: [https://golang.org/dl/](https://golang.org/dl/)

2. Clone the Alterix repository to your local machine:

   ```git clone https://github.com/mtnmunuklu/alterix.git```


3. Navigate to the project directory:
 ```
 cd alterix
 ```

4. Compile the Alterix executable:
 ```
 go build -o alterix
 ```

### Q: What is the license for Alterix?

A: Alterix is licensed under the MIT License. See [LICENSE](LICENSE) for the full text of the license.

### Q: How can I contribute to Alterix?

A: We welcome contributions to Alterix! If you would like to contribute to the project, please follow these steps:

1. Fork the Alterix repository on GitHub.
2. Create a new branch for your changes.
3. Make your changes and commit them to your branch.
4. Push your changes to your forked repository.
5. Submit a pull request from your branch to the main Alterix repository.

For more details, please refer to our [Contributing Guidelines](https://github.com/mtnmunuklu/alterix/blob/main/CONTRIBUTING.md).

### Q: Where can I find more information about Sigma?

A: More information about Sigma can be found on the official Sigma GitHub repository: [https://github.com/Neo23x0/sigma](https://github.com/Neo23x0/sigma)

### Q: Who can I contact for support or inquiries?

A: For support or inquiries, you can contact the project maintainer at [mtnmunuklu@gmail.com](mailto:mtnmunuklu@gmail.com).

### Q: Can I use Alterix in my commercial projects?
A: Alterix is licensed under the MIT License, which allows you to use, modify, and distribute it, including for commercial purposes. However, we recommend reviewing the license file (LICENSE) for full details and legal considerations.

### Q: How frequently is Alterix updated?
A: The frequency of updates may vary depending on the project's development cycle and community contributions. It is recommended to regularly check the project's GitHub repository for the latest updates and releases.
