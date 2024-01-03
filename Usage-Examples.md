In this section, you will find detailed instructions on how to use Alterix effectively. We provide examples for different scenarios to demonstrate the capabilities of the tool.

### Converting Sigma and YARA Rules

To convert Sigma and YARA rules to the query language of CRYPTTECH's SIEM product, follow these steps:

1. Ensure you have Sigma rules in YAML format, which can be found in the [Sigma GitHub repository](https://github.com/Neo23x0/sigma/tree/master/rules). Additionally, prepare YARA rules, typically stored in plain text files.

2. Obtain the configuration file (**crypttech_config.yml**) for CRYPTTECH's SIEM product from your system administrator. This configuration file is used for mapping column names and other necessary settings.

3. Open a terminal or command prompt and navigate to the directory where Alterix is installed.

4. Run the following command to convert Sigma rules, replacing `<path-to-sigma-rules>` with the location of your Sigma rules file or directory:

   ```shell
   ./alterix -sigma -filepath <path-to-sigma-rules> -config <path-to-config>
   ```
   For YARA rules, replace `<path-to-yara-rules>`:
   
   ```shell
   ./alterix -yara -filepath <path-to-yara-rules> -config <path-to-config>
   ```
Alterix will process the Sigma rules and generate the corresponding queries based on the column mappings specified in the **crypttech_config.yml** file.

### Advanced Options

Alterix provides additional options to customize the conversion process. Here are a few examples:

* JSON Output: To obtain the output in JSON format, add the `-json` flag to the command:

  ```shell
  ./alterix -sigma -filepath <path-to-sigma-rules> -config <path-to-config> -json
  ```
  For YARA rules:

  ```shell
  ./alterix -yara -filepath <path-to-yara-rules> -config <path-to-config> -json
  ```

* Custom Output Directory: To specify a custom directory for the output files, use the `-output` flag followed by the desired directory path:
  
  ```shell
  ./alterix -sigma -filepath <path-to-sigma-rules> -config <path-to-config> -output <output-directory>
  ```

  For YARA rules:

  ```shell
  ./alterix -yara -filepath <path-to-yara-rules> -config <path-to-config> -output <output-directory>
  ```

Feel free to experiment with different options and explore the full potential of Alterix in adapting Sigma rules to CRYPTTECH's SIEM product.

### Examples

Here are a few examples to demonstrate the usage of Alterix:

1. Converting Single Rule:

   ```shell
   ./alterix -sigma -filepath sigma_rules/rules/windows_process_creation.yml -config crypttech_config.yml
   ```

   This command converts the `windows_process_creation.yml` Sigma rule to the query language based on the column mappings specified in `crypttech_config.yml`

2. Bulk Conversion with JSON Output:
   
   ```shell
   ./alterix -sigma -filepath sigma_rules/rules -config crypttech_config.yml -json -output converted_rules/
   ```
   This command converts all Sigma rules in the `sigma_rules/alerts` directory to the query language based on the column mappings specified in `crypttech_config.yml` and saves the output in JSON format in the `converted_rules/` directory.

3. Converting YARA Rules:
   ```shell
   ./alterix -yara -filepath yara_rules/rules -config crypttech_config.yml
   ```
   This command converts all YARA rules in the `yara_rules/rules` directory to the query language based on the column mappings specified in `crypttech_config.yml`.

### Docker Usage

After setting up the Docker image and container using the provided setup script, you can execute the Alterix command within the Docker container using docker exec. Here's the command:

   ```shell
   docker exec alterix ./alterix -sigma -filepath /sigma_rules -config /config/crypttech_config.yml -json -output /output
   ```
Replace /rules with the path to your Sigma rules, and /config with the path to your crypttech_config.yml file. For YARA rules, replace -sigma with -yara.