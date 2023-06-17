To get started with Alterix, follow these steps:

1. **Installation**: Download the latest release of Alterix from the [GitHub releases page](https://github.com/mtnmunuklu/alterix/releases) based on your operating system (Windows, Linux, or macOS). Extract the contents of the ZIP file to a directory of your choice. Make sure the directory containing the Alterix executable is added to your system's PATH environment variable.

2. **Prepare Sigma Rules**: Sigma rules are written in YAML format and can be obtained from the [Sigma GitHub repository](https://github.com/Neo23x0/sigma/tree/master/rules). Choose the relevant rules for your use case or create your own.

3. **Obtain Configuration File**: Obtain the configuration file for your SIEM product. This file contains the necessary mappings for column names.

4. **Run Alterix**: Open a command prompt or terminal and navigate to the directory where you extracted the Alterix executable. Use the following command to convert Sigma rules to your SIEM product's query language:

   ```
   alterix -filepath <path-to-rules> -config <path-to-config> [-json] [-output <output-directory>]
   ```
   Replace `<path-to-rules>` with the location of your Sigma rules file and `<path-to-config>` with the location of your configuration file. You can use the optional flags `-json` to specify JSON output and `-output` to define the directory for output files.

5. **Review Output**: Alterix will process the rules and generate the corresponding queries for your SIEM product. The output will be displayed in the console or saved to the specified output directory. Review the generated queries and use them as needed in your SIEM system.

Now you are ready to use Alterix and leverage your Sigma rules with your SIEM product!