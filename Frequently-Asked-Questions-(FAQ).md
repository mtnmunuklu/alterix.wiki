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

A: Contributions to Alterix are welcome and encouraged! To contribute to the project, please follow these steps:
1. Fork the repository.
2. Create a new branch for your changes.
3. Make your changes and commit them.
4. Push your changes to your fork.
5. Submit a pull request.

Please make sure your code follows the Go code style guidelines and includes appropriate tests.

### Q: Where can I find more information about Sigma?

A: More information about Sigma can be found on the official Sigma GitHub repository: [https://github.com/Neo23x0/sigma](https://github.com/Neo23x0/sigma)

### Q: Who can I contact for support or inquiries?

A: For support or inquiries, you can contact the project maintainer at [mtnmunuklu@gmail.com](mailto:mtnmunuklu@gmail.com).
