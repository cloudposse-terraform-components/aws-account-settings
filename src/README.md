---
tags:
  - component/account-settings
  - layer/accounts
  - provider/aws
  - privileged
---

# Component: `account-settings`

This component is responsible for provisioning account-level settings: AWS Account Alias, EBS encryption, S3 block public access, alternate contacts, SSM session preferences and session logging, SSM Automation logging, SSM Default Host Management Configuration, EBS snapshot block public access, EC2 instance metadata defaults, EC2 AMI block public access, and EMR block public access configuration.
## Introduction

> [!WARNING]
> The latest version of this component (version 2) assumes you have Atmos Auth set up, and it has a very simple `providers.tf`.
>
> If you are still using `aws-teams` and `team-roles`, update your `component.yaml` to use `providers.depth-1.tf` from
> [cloudposse-terraform-components/mixins](https://github.com/cloudposse-terraform-components/mixins/blob/main/src/mixins/providers.depth-1.tf) via:
>
> ```yaml
> mixins:
>   # Use upstream mixin for providers.tf without account-map dependency
>   - uri: https://raw.githubusercontent.com/cloudposse-terraform-components/mixins/{{ .Version }}/src/mixins/providers.depth-1.tf
>     version: v0.3.2
>     filename: providers.tf
> ```
>
> to overwrite the current one.
## Usage

**Stack Level**: Global

Here's an example snippet for how to use this component. It's suggested to apply this component to all accounts, so
create a file `stacks/catalog/account-settings.yaml` with the following content and then import that file in each
account's global stack (overriding any parameters as needed):

```yaml
components:
  terraform:
    account-settings:
      vars:
        enabled: true
        account_alias_enabled: true
        s3_block_public_access_enabled: true
        ebs_default_encryption_enabled: true
        ebs_snapshot_block_public_access_enabled: true
        ec2_instance_metadata_defaults_enabled: true
        ec2_image_block_public_access_enabled: true
        emr_block_public_access_enabled: true
        ssm_block_public_document_sharing: true
        billing_contact:
          name: "John Doe"
          title: "CFO"
          email_address: "billing@example.com"
          phone_number: "+1-555-123-4567"
        operations_contact:
          name: "Jane Smith"
          title: "DevOps Lead"
          email_address: "ops@example.com"
          phone_number: "+1-555-234-5678"
        security_contact:
          name: "Bob Wilson"
          title: "CISO"
          email_address: "security@example.com"
          phone_number: "+1-555-345-6789"
        ssm_session_preferences_enabled: true
        ssm_session_idle_timeout_minutes: 30
```

### SSM Default Host Management Configuration

[Default Host Management Configuration](https://docs.aws.amazon.com/systems-manager/latest/userguide/fleet-manager-default-host-management-configuration.html)
lets Systems Manager manage every EC2 instance in the account and Region without an instance profile. Instances must
use IMDSv2 and run SSM Agent 3.2.582.0 or later.

The IAM role is global but the service setting is Regional and must be turned on in each Region. When this component
is deployed to several Regions of the same account, create the role in one Region only:

```yaml
# Home Region (for example, the us-east-1 stack): creates the role and turns the setting on
components:
  terraform:
    account-settings:
      vars:
        ssm_default_host_management_enabled: true

# Every other Region: turns the setting on and references the existing role by name
components:
  terraform:
    account-settings:
      vars:
        ssm_default_host_management_enabled: true
        ssm_default_host_management_role_enabled: false
```

Set `ssm_default_host_management_role_enabled: false` everywhere and `ssm_default_host_management_role_name` /
`ssm_default_host_management_role_path` to use a role managed elsewhere. Destroying the component, or setting
`ssm_default_host_management_enabled: false`, resets the service setting, which turns the feature off in that Region.

### SSM Session Manager logging and Automation logging

Session Manager preferences can also send session logs to S3 and/or CloudWatch Logs, encrypt session data with KMS,
and set a Run As user. Options left unset are not written to the preferences document, so it stays unchanged until
one of them is set. The bucket, log group and KMS key must already exist, and the instance role needs permission to
write to them.

Automation logging sends the output of `aws:executeScript` actions to CloudWatch Logs (Security Hub control SSM.6).
Both are Regional, like the other SSM settings in this component.

```yaml
components:
  terraform:
    account-settings:
      vars:
        ssm_session_preferences_enabled: true
        ssm_session_s3_bucket_name: "acme-ssm-session-logs"
        ssm_session_s3_key_prefix: "session-logs"
        ssm_session_cloudwatch_log_group_name: "/aws/ssm/session-logs"
        ssm_session_kms_key_id: "alias/ssm-sessions"
        ssm_automation_cloudwatch_logging_enabled: true
        # Optional; defaults to /aws/ssm/automation/executeScript
        ssm_automation_cloudwatch_log_group_name: "/aws/ssm/automation"
```

<!-- prettier-ignore-start -->
<!-- prettier-ignore-end -->


<!-- markdownlint-disable -->
## Requirements

| Name | Version |
| ---- | ------- |
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.7.0 |
| <a name="requirement_aws"></a> [aws](#requirement\_aws) | >= 6.0.0 |

## Modules

| Name | Source | Version |
| ---- | ------ | ------- |
| <a name="module_this"></a> [this](#module\_this) | cloudposse/label/null | 0.25.0 |

## Resources

| Name | Type |
| ---- | ---- |
| [aws_account_alternate_contact.billing](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/account_alternate_contact) | resource |
| [aws_account_alternate_contact.operations](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/account_alternate_contact) | resource |
| [aws_account_alternate_contact.security](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/account_alternate_contact) | resource |
| [aws_ebs_default_kms_key.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ebs_default_kms_key) | resource |
| [aws_ebs_encryption_by_default.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ebs_encryption_by_default) | resource |
| [aws_ebs_snapshot_block_public_access.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ebs_snapshot_block_public_access) | resource |
| [aws_ec2_image_block_public_access.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ec2_image_block_public_access) | resource |
| [aws_ec2_instance_metadata_defaults.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ec2_instance_metadata_defaults) | resource |
| [aws_emr_block_public_access_configuration.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/emr_block_public_access_configuration) | resource |
| [aws_iam_account_alias.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_account_alias) | resource |
| [aws_iam_role.ssm_default_host_management](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role) | resource |
| [aws_iam_role_policy_attachment.ssm_default_host_management](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role_policy_attachment) | resource |
| [aws_s3_account_public_access_block.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_account_public_access_block) | resource |
| [aws_ssm_document.session_manager_prefs](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ssm_document) | resource |
| [aws_ssm_service_setting.automation_log_destination](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ssm_service_setting) | resource |
| [aws_ssm_service_setting.automation_log_group_name](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ssm_service_setting) | resource |
| [aws_ssm_service_setting.block_public_document_sharing](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ssm_service_setting) | resource |
| [aws_ssm_service_setting.default_host_management](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ssm_service_setting) | resource |
| [aws_partition.current](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/partition) | data source |

## Inputs

| Name | Description | Type | Default | Required |
| ---- | ----------- | ---- | ------- | :------: |
| <a name="input_account_alias"></a> [account\_alias](#input\_account\_alias) | The IAM account alias. If not set, uses the module ID | `string` | `null` | no |
| <a name="input_account_alias_enabled"></a> [account\_alias\_enabled](#input\_account\_alias\_enabled) | Whether to create the IAM account alias | `bool` | `true` | no |
| <a name="input_additional_tag_map"></a> [additional\_tag\_map](#input\_additional\_tag\_map) | Additional key-value pairs to add to each map in `tags_as_list_of_maps`. Not added to `tags` or `id`.<br/>This is for some rare cases where resources want additional configuration of tags<br/>and therefore take a list of maps with tag key, value, and additional configuration. | `map(string)` | `{}` | no |
| <a name="input_attributes"></a> [attributes](#input\_attributes) | ID element. Additional attributes (e.g. `workers` or `cluster`) to add to `id`,<br/>in the order they appear in the list. New attributes are appended to the<br/>end of the list. The elements of the list are joined by the `delimiter`<br/>and treated as a single ID element. | `list(string)` | `[]` | no |
| <a name="input_billing_contact"></a> [billing\_contact](#input\_billing\_contact) | Billing alternate contact information | <pre>object({<br/>    name          = string<br/>    title         = string<br/>    email_address = string<br/>    phone_number  = string<br/>  })</pre> | `null` | no |
| <a name="input_context"></a> [context](#input\_context) | Single object for setting entire context at once.<br/>See description of individual variables for details.<br/>Leave string and numeric variables as `null` to use default value.<br/>Individual variable settings (non-null) override settings in context object,<br/>except for attributes, tags, and additional\_tag\_map, which are merged. | `any` | <pre>{<br/>  "additional_tag_map": {},<br/>  "attributes": [],<br/>  "delimiter": null,<br/>  "descriptor_formats": {},<br/>  "enabled": true,<br/>  "environment": null,<br/>  "id_length_limit": null,<br/>  "label_key_case": null,<br/>  "label_order": [],<br/>  "label_value_case": null,<br/>  "labels_as_tags": [<br/>    "unset"<br/>  ],<br/>  "name": null,<br/>  "namespace": null,<br/>  "regex_replace_chars": null,<br/>  "stage": null,<br/>  "tags": {},<br/>  "tenant": null<br/>}</pre> | no |
| <a name="input_delimiter"></a> [delimiter](#input\_delimiter) | Delimiter to be used between ID elements.<br/>Defaults to `-` (hyphen). Set to `""` to use no delimiter at all. | `string` | `null` | no |
| <a name="input_descriptor_formats"></a> [descriptor\_formats](#input\_descriptor\_formats) | Describe additional descriptors to be output in the `descriptors` output map.<br/>Map of maps. Keys are names of descriptors. Values are maps of the form<br/>`{<br/>  format = string<br/>  labels = list(string)<br/>}`<br/>(Type is `any` so the map values can later be enhanced to provide additional options.)<br/>`format` is a Terraform format string to be passed to the `format()` function.<br/>`labels` is a list of labels, in order, to pass to `format()` function.<br/>Label values will be normalized before being passed to `format()` so they will be<br/>identical to how they appear in `id`.<br/>Default is `{}` (`descriptors` output will be empty). | `any` | `{}` | no |
| <a name="input_ebs_default_encryption_enabled"></a> [ebs\_default\_encryption\_enabled](#input\_ebs\_default\_encryption\_enabled) | Whether to enable EBS default encryption | `bool` | `true` | no |
| <a name="input_ebs_default_kms_key_arn"></a> [ebs\_default\_kms\_key\_arn](#input\_ebs\_default\_kms\_key\_arn) | The ARN of the KMS key for EBS default encryption. If not set, uses the AWS-managed key. | `string` | `null` | no |
| <a name="input_ebs_snapshot_block_public_access_enabled"></a> [ebs\_snapshot\_block\_public\_access\_enabled](#input\_ebs\_snapshot\_block\_public\_access\_enabled) | Whether to enable EBS snapshot block public access | `bool` | `true` | no |
| <a name="input_ebs_snapshot_block_public_access_state"></a> [ebs\_snapshot\_block\_public\_access\_state](#input\_ebs\_snapshot\_block\_public\_access\_state) | The state of EBS snapshot block public access. Valid values are 'block-all-sharing', 'block-new-sharing', and 'unblocked'. | `string` | `"block-all-sharing"` | no |
| <a name="input_ec2_image_block_public_access_enabled"></a> [ec2\_image\_block\_public\_access\_enabled](#input\_ec2\_image\_block\_public\_access\_enabled) | Whether to enable EC2 AMI block public access | `bool` | `true` | no |
| <a name="input_ec2_image_block_public_access_state"></a> [ec2\_image\_block\_public\_access\_state](#input\_ec2\_image\_block\_public\_access\_state) | The state of EC2 AMI block public access. Valid values are 'block-new-sharing' and 'unblocked'. | `string` | `"block-new-sharing"` | no |
| <a name="input_ec2_instance_metadata_defaults_enabled"></a> [ec2\_instance\_metadata\_defaults\_enabled](#input\_ec2\_instance\_metadata\_defaults\_enabled) | Whether to configure EC2 instance metadata defaults | `bool` | `true` | no |
| <a name="input_ec2_instance_metadata_http_endpoint"></a> [ec2\_instance\_metadata\_http\_endpoint](#input\_ec2\_instance\_metadata\_http\_endpoint) | Whether the instance metadata service is available. Valid values are 'enabled', 'disabled', and 'no-preference'. | `string` | `"enabled"` | no |
| <a name="input_ec2_instance_metadata_http_put_response_hop_limit"></a> [ec2\_instance\_metadata\_http\_put\_response\_hop\_limit](#input\_ec2\_instance\_metadata\_http\_put\_response\_hop\_limit) | The desired HTTP PUT response hop limit for instance metadata requests. Valid values are between 1 and 64, or -1 for no preference. | `number` | `1` | no |
| <a name="input_ec2_instance_metadata_http_tokens"></a> [ec2\_instance\_metadata\_http\_tokens](#input\_ec2\_instance\_metadata\_http\_tokens) | Whether the instance metadata service requires session tokens (IMDSv2). Valid values are 'required', 'optional', and 'no-preference'. | `string` | `"required"` | no |
| <a name="input_ec2_instance_metadata_tags"></a> [ec2\_instance\_metadata\_tags](#input\_ec2\_instance\_metadata\_tags) | Whether to enable access to instance tags from the instance metadata service. Valid values are 'enabled', 'disabled', and 'no-preference'. | `string` | `"enabled"` | no |
| <a name="input_emr_block_public_access_enabled"></a> [emr\_block\_public\_access\_enabled](#input\_emr\_block\_public\_access\_enabled) | Whether to configure EMR block public access | `bool` | `true` | no |
| <a name="input_emr_block_public_security_group_rules"></a> [emr\_block\_public\_security\_group\_rules](#input\_emr\_block\_public\_security\_group\_rules) | Whether to block EMR clusters from being created with public security group rules | `bool` | `true` | no |
| <a name="input_emr_permitted_public_security_group_rule_ranges"></a> [emr\_permitted\_public\_security\_group\_rule\_ranges](#input\_emr\_permitted\_public\_security\_group\_rule\_ranges) | List of permitted port ranges for public security group rules in EMR. Each object must have min\_range and max\_range. Default is an empty list (no permitted ranges). | <pre>list(object({<br/>    min_range = number<br/>    max_range = number<br/>  }))</pre> | `[]` | no |
| <a name="input_enabled"></a> [enabled](#input\_enabled) | Set to false to prevent the module from creating any resources | `bool` | `null` | no |
| <a name="input_environment"></a> [environment](#input\_environment) | ID element. Usually used for region e.g. 'uw2', 'us-west-2', OR role 'prod', 'staging', 'dev', 'UAT' | `string` | `null` | no |
| <a name="input_id_length_limit"></a> [id\_length\_limit](#input\_id\_length\_limit) | Limit `id` to this many characters (minimum 6).<br/>Set to `0` for unlimited length.<br/>Set to `null` for keep the existing setting, which defaults to `0`.<br/>Does not affect `id_full`. | `number` | `null` | no |
| <a name="input_import_account_alias"></a> [import\_account\_alias](#input\_import\_account\_alias) | Set to the existing IAM account alias to import it into Terraform state. Set to null after successful import. | `string` | `null` | no |
| <a name="input_label_key_case"></a> [label\_key\_case](#input\_label\_key\_case) | Controls the letter case of the `tags` keys (label names) for tags generated by this module.<br/>Does not affect keys of tags passed in via the `tags` input.<br/>Possible values: `lower`, `title`, `upper`.<br/>Default value: `title`. | `string` | `null` | no |
| <a name="input_label_order"></a> [label\_order](#input\_label\_order) | The order in which the labels (ID elements) appear in the `id`.<br/>Defaults to ["namespace", "environment", "stage", "name", "attributes"].<br/>You can omit any of the 6 labels ("tenant" is the 6th), but at least one must be present. | `list(string)` | `null` | no |
| <a name="input_label_value_case"></a> [label\_value\_case](#input\_label\_value\_case) | Controls the letter case of ID elements (labels) as included in `id`,<br/>set as tag values, and output by this module individually.<br/>Does not affect values of tags passed in via the `tags` input.<br/>Possible values: `lower`, `title`, `upper` and `none` (no transformation).<br/>Set this to `title` and set `delimiter` to `""` to yield Pascal Case IDs.<br/>Default value: `lower`. | `string` | `null` | no |
| <a name="input_labels_as_tags"></a> [labels\_as\_tags](#input\_labels\_as\_tags) | Set of labels (ID elements) to include as tags in the `tags` output.<br/>Default is to include all labels.<br/>Tags with empty values will not be included in the `tags` output.<br/>Set to `[]` to suppress all generated tags.<br/>**Notes:**<br/>  The value of the `name` tag, if included, will be the `id`, not the `name`.<br/>  Unlike other `null-label` inputs, the initial setting of `labels_as_tags` cannot be<br/>  changed in later chained modules. Attempts to change it will be silently ignored. | `set(string)` | <pre>[<br/>  "default"<br/>]</pre> | no |
| <a name="input_name"></a> [name](#input\_name) | ID element. Usually the component or solution name, e.g. 'app' or 'jenkins'.<br/>This is the only ID element not also included as a `tag`.<br/>The "name" tag is set to the full `id` string. There is no tag with the value of the `name` input. | `string` | `null` | no |
| <a name="input_namespace"></a> [namespace](#input\_namespace) | ID element. Usually an abbreviation of your organization name, e.g. 'eg' or 'cp', to help ensure generated IDs are globally unique | `string` | `null` | no |
| <a name="input_operations_contact"></a> [operations\_contact](#input\_operations\_contact) | Operations alternate contact information | <pre>object({<br/>    name          = string<br/>    title         = string<br/>    email_address = string<br/>    phone_number  = string<br/>  })</pre> | `null` | no |
| <a name="input_regex_replace_chars"></a> [regex\_replace\_chars](#input\_regex\_replace\_chars) | Terraform regular expression (regex) string.<br/>Characters matching the regex will be removed from the ID elements.<br/>If not set, `"/[^a-zA-Z0-9-]/"` is used to remove all characters other than hyphens, letters and digits. | `string` | `null` | no |
| <a name="input_region"></a> [region](#input\_region) | AWS Region | `string` | n/a | yes |
| <a name="input_s3_block_public_access_enabled"></a> [s3\_block\_public\_access\_enabled](#input\_s3\_block\_public\_access\_enabled) | Whether to enable S3 account-level public access block | `bool` | `true` | no |
| <a name="input_s3_block_public_acls"></a> [s3\_block\_public\_acls](#input\_s3\_block\_public\_acls) | Whether to block public ACLs | `bool` | `true` | no |
| <a name="input_s3_block_public_policy"></a> [s3\_block\_public\_policy](#input\_s3\_block\_public\_policy) | Whether to block public bucket policies | `bool` | `true` | no |
| <a name="input_s3_ignore_public_acls"></a> [s3\_ignore\_public\_acls](#input\_s3\_ignore\_public\_acls) | Whether to ignore public ACLs | `bool` | `true` | no |
| <a name="input_s3_restrict_public_buckets"></a> [s3\_restrict\_public\_buckets](#input\_s3\_restrict\_public\_buckets) | Whether to restrict public buckets | `bool` | `true` | no |
| <a name="input_security_contact"></a> [security\_contact](#input\_security\_contact) | Security alternate contact information | <pre>object({<br/>    name          = string<br/>    title         = string<br/>    email_address = string<br/>    phone_number  = string<br/>  })</pre> | `null` | no |
| <a name="input_ssm_automation_cloudwatch_log_group_name"></a> [ssm\_automation\_cloudwatch\_log\_group\_name](#input\_ssm\_automation\_cloudwatch\_log\_group\_name) | CloudWatch Logs log group for Automation `aws:executeScript` output (service setting `/ssm/automation/customer-script-log-group-name`). Leave `null` to use the AWS default `/aws/ssm/automation/executeScript`. Only used when `ssm_automation_cloudwatch_logging_enabled` is `true`. | `string` | `null` | no |
| <a name="input_ssm_automation_cloudwatch_logging_enabled"></a> [ssm\_automation\_cloudwatch\_logging\_enabled](#input\_ssm\_automation\_cloudwatch\_logging\_enabled) | Whether to send the output of Automation `aws:executeScript` actions to CloudWatch Logs (service setting `/ssm/automation/customer-script-log-destination`) | `bool` | `false` | no |
| <a name="input_ssm_block_public_document_sharing"></a> [ssm\_block\_public\_document\_sharing](#input\_ssm\_block\_public\_document\_sharing) | Whether to block public document sharing in SSM | `bool` | `false` | no |
| <a name="input_ssm_default_host_management_enabled"></a> [ssm\_default\_host\_management\_enabled](#input\_ssm\_default\_host\_management\_enabled) | Whether to turn on SSM Default Host Management Configuration in this Region by setting the<br/>`/ssm/managed-instance/default-ec2-instance-management-role` service setting. The service setting is Regional and<br/>must be turned on in every Region where EC2 instances should be managed. | `bool` | `false` | no |
| <a name="input_ssm_default_host_management_role_enabled"></a> [ssm\_default\_host\_management\_role\_enabled](#input\_ssm\_default\_host\_management\_role\_enabled) | Whether to create the IAM role used by Default Host Management Configuration. IAM roles are global, so when this<br/>component is deployed to several Regions of the same account, set this to `true` in one Region only and to `false`<br/>in the others (they reference the role by name). Only used when `ssm_default_host_management_enabled` is `true`. | `bool` | `true` | no |
| <a name="input_ssm_default_host_management_role_name"></a> [ssm\_default\_host\_management\_role\_name](#input\_ssm\_default\_host\_management\_role\_name) | Name of the IAM role used by Default Host Management Configuration | `string` | `"AWSSystemsManagerDefaultEC2InstanceManagementRole"` | no |
| <a name="input_ssm_default_host_management_role_path"></a> [ssm\_default\_host\_management\_role\_path](#input\_ssm\_default\_host\_management\_role\_path) | IAM path of the Default Host Management Configuration role. Must begin and end with `/`. | `string` | `"/service-role/"` | no |
| <a name="input_ssm_session_cloudwatch_encryption_enabled"></a> [ssm\_session\_cloudwatch\_encryption\_enabled](#input\_ssm\_session\_cloudwatch\_encryption\_enabled) | Whether Session Manager only sends session logs to the log group when the log group is encrypted | `bool` | `true` | no |
| <a name="input_ssm_session_cloudwatch_log_group_name"></a> [ssm\_session\_cloudwatch\_log\_group\_name](#input\_ssm\_session\_cloudwatch\_log\_group\_name) | Name of the CloudWatch Logs log group that receives SSM Session Manager session logs. Leave `null` to turn off CloudWatch Logs logging. Only used when `ssm_session_preferences_enabled` is `true`. | `string` | `null` | no |
| <a name="input_ssm_session_cloudwatch_streaming_enabled"></a> [ssm\_session\_cloudwatch\_streaming\_enabled](#input\_ssm\_session\_cloudwatch\_streaming\_enabled) | Whether session logs are streamed to CloudWatch Logs continuously (`true`) or uploaded when the session ends (`false`) | `bool` | `true` | no |
| <a name="input_ssm_session_idle_timeout_minutes"></a> [ssm\_session\_idle\_timeout\_minutes](#input\_ssm\_session\_idle\_timeout\_minutes) | The idle session timeout in minutes for SSM Session Manager. AWS default is 20 minutes. | `number` | `20` | no |
| <a name="input_ssm_session_kms_key_id"></a> [ssm\_session\_kms\_key\_id](#input\_ssm\_session\_kms\_key\_id) | ID or ARN of the KMS key used to encrypt session data between the client and managed nodes. Leave `null` to turn off KMS encryption of session data. | `string` | `null` | no |
| <a name="input_ssm_session_preferences_enabled"></a> [ssm\_session\_preferences\_enabled](#input\_ssm\_session\_preferences\_enabled) | Whether to configure SSM Session Manager preferences (idle timeout) | `bool` | `false` | no |
| <a name="input_ssm_session_run_as_default_user"></a> [ssm\_session\_run\_as\_default\_user](#input\_ssm\_session\_run\_as\_default\_user) | Operating system user that Linux and macOS sessions run as. Setting it turns on Run As support. Leave `null` to keep the default `ssm-user`. | `string` | `null` | no |
| <a name="input_ssm_session_s3_bucket_name"></a> [ssm\_session\_s3\_bucket\_name](#input\_ssm\_session\_s3\_bucket\_name) | Name of the S3 bucket that receives SSM Session Manager session logs. Leave `null` to turn off S3 logging. Only used when `ssm_session_preferences_enabled` is `true`. | `string` | `null` | no |
| <a name="input_ssm_session_s3_encryption_enabled"></a> [ssm\_session\_s3\_encryption\_enabled](#input\_ssm\_session\_s3\_encryption\_enabled) | Whether Session Manager only writes session logs to the S3 bucket when the bucket is encrypted | `bool` | `true` | no |
| <a name="input_ssm_session_s3_key_prefix"></a> [ssm\_session\_s3\_key\_prefix](#input\_ssm\_session\_s3\_key\_prefix) | Key prefix for SSM Session Manager session logs in `ssm_session_s3_bucket_name` | `string` | `null` | no |
| <a name="input_stage"></a> [stage](#input\_stage) | ID element. Usually used to indicate role, e.g. 'prod', 'staging', 'source', 'build', 'test', 'deploy', 'release' | `string` | `null` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | Additional tags (e.g. `{'BusinessUnit': 'XYZ'}`).<br/>Neither the tag keys nor the tag values will be modified by this module. | `map(string)` | `{}` | no |
| <a name="input_tenant"></a> [tenant](#input\_tenant) | ID element \_(Rarely used, not included by default)\_. A customer identifier, indicating who this instance of a resource is for | `string` | `null` | no |

## Outputs

| Name | Description |
| ---- | ----------- |
| <a name="output_account_alias"></a> [account\_alias](#output\_account\_alias) | The IAM account alias |
| <a name="output_billing_contact_configured"></a> [billing\_contact\_configured](#output\_billing\_contact\_configured) | Whether billing contact was configured |
| <a name="output_ebs_encryption_configured"></a> [ebs\_encryption\_configured](#output\_ebs\_encryption\_configured) | Whether EBS default encryption was configured |
| <a name="output_ebs_snapshot_block_public_access_configured"></a> [ebs\_snapshot\_block\_public\_access\_configured](#output\_ebs\_snapshot\_block\_public\_access\_configured) | Whether EBS snapshot block public access was configured |
| <a name="output_ebs_snapshot_block_public_access_state"></a> [ebs\_snapshot\_block\_public\_access\_state](#output\_ebs\_snapshot\_block\_public\_access\_state) | The state of EBS snapshot block public access |
| <a name="output_ec2_image_block_public_access_configured"></a> [ec2\_image\_block\_public\_access\_configured](#output\_ec2\_image\_block\_public\_access\_configured) | Whether EC2 AMI block public access was configured |
| <a name="output_ec2_image_block_public_access_state"></a> [ec2\_image\_block\_public\_access\_state](#output\_ec2\_image\_block\_public\_access\_state) | The state of EC2 AMI block public access |
| <a name="output_ec2_instance_metadata_defaults_configured"></a> [ec2\_instance\_metadata\_defaults\_configured](#output\_ec2\_instance\_metadata\_defaults\_configured) | Whether EC2 instance metadata defaults were configured |
| <a name="output_emr_block_public_access_configured"></a> [emr\_block\_public\_access\_configured](#output\_emr\_block\_public\_access\_configured) | Whether EMR block public access was configured |
| <a name="output_operations_contact_configured"></a> [operations\_contact\_configured](#output\_operations\_contact\_configured) | Whether operations contact was configured |
| <a name="output_s3_public_access_block_configured"></a> [s3\_public\_access\_block\_configured](#output\_s3\_public\_access\_block\_configured) | Whether S3 public access block was configured |
| <a name="output_security_contact_configured"></a> [security\_contact\_configured](#output\_security\_contact\_configured) | Whether security contact was configured |
| <a name="output_ssm_automation_cloudwatch_logging_configured"></a> [ssm\_automation\_cloudwatch\_logging\_configured](#output\_ssm\_automation\_cloudwatch\_logging\_configured) | Whether SSM Automation output logging to CloudWatch Logs was configured |
| <a name="output_ssm_block_public_document_sharing_configured"></a> [ssm\_block\_public\_document\_sharing\_configured](#output\_ssm\_block\_public\_document\_sharing\_configured) | Whether SSM block public document sharing was configured |
| <a name="output_ssm_default_host_management_configured"></a> [ssm\_default\_host\_management\_configured](#output\_ssm\_default\_host\_management\_configured) | Whether SSM Default Host Management Configuration was turned on in this Region |
| <a name="output_ssm_default_host_management_role_arn"></a> [ssm\_default\_host\_management\_role\_arn](#output\_ssm\_default\_host\_management\_role\_arn) | ARN of the Default Host Management Configuration IAM role, when created by this component |
| <a name="output_ssm_session_idle_timeout_minutes"></a> [ssm\_session\_idle\_timeout\_minutes](#output\_ssm\_session\_idle\_timeout\_minutes) | The configured SSM session idle timeout in minutes |
| <a name="output_ssm_session_logging_configured"></a> [ssm\_session\_logging\_configured](#output\_ssm\_session\_logging\_configured) | Whether SSM Session Manager session logging (S3 or CloudWatch Logs) was configured |
| <a name="output_ssm_session_preferences_configured"></a> [ssm\_session\_preferences\_configured](#output\_ssm\_session\_preferences\_configured) | Whether SSM Session Manager preferences were configured |
<!-- markdownlint-restore -->



## References


- [cloudposse-terraform-components](https://github.com/orgs/cloudposse-terraform-components/repositories) - Cloud Posse's upstream component




[<img src="https://cloudposse.com/logo-300x69.svg" height="32" align="right"/>](https://cpco.io/homepage?utm_source=github&utm_medium=readme&utm_campaign=cloudposse-terraform-components/aws-account-settings&utm_content=)

