# Terraform module: AWS Organizations OUs by path

An open-source Terraform module to create and/or expose AWS Organizations Organizational Units with their paths from the Organization root.

- Can be used as a **resource** or **data source** with the same outputs.
- Supports up to **5 levels** of Organizational Units (AWS Quota).
- Define your organization structure as a map.
- Tag each OU and cascade tags to child OUs.
- Generates OrgPaths, to be used with the `aws:PrincipalOrgPaths` and `aws:ResourceOrgPaths` IAM conditions.
- Organizational Units are exposed via a list and indexed maps, see <a name="Outputs"></a> [Outputs](#Outputs) for more information.

<br/>
Each OU is represented as a map with attributes

- `arn` - ARN of the OU.
- `child_accounts` - List of AWS accounts that are direct children of the OU. Dependent upon the `include_child_accounts` variable.
  - `arn` - ARN of the account.
  - `email` - Email of the account.
  - `id` - Identifier of the account.
  - `name` - Name of the account.
- `descendant_accounts` - List of AWS accounts that are direct children or descendants of the OU. Dependent upon the `include_descendant_accounts` variable.
  - `arn` - ARN of the account.
  - `email` - Email of the account.
  - `id` - Identifier of the account.
  - `name` - Name of the account.
- `id` - ID of the OU.
- `name` - Name of the OU.
- `name_path` - Path to the OU using OU names, delimited by the `name_path_delimiter` variable.
- `org_path` - Path to the OU from the Organization ID, to be used with the `aws:PrincipalOrgPaths` and `aws:ResourceOrgPaths` IAM conditions.
- `parent_id` - ID of the OU's direct parent.
- `tags` - Map of tags associated with the OU. Dependent upon the `include_ou_tags` or `organization_structure` variables.

## Usage

### As a resource

```hcl
module "ous" {
  source = "nationalarchives/organizations-ous-by-path/aws"
  # It's recommended to explicitly constrain the acceptable version numbers to avoid unexpected or unwanted changes.

  organization_structure = {
    "Level 1 OU" = {
      "Level 2 OU" = {
        "Level 3 OU" = {
          "Level 4 OU" = {
            "Level 5 OU"   = {},
            "Level 5 OU-2" = {}
          }
        }
      }
    },
    "Level 1 OU-2" = {}
  }
}

data "aws_iam_policy_document" "scp" {
  statement {
    effect    = "Allow"
    actions   = ["*"]
    resources = ["*"]
  }
}
resource "aws_organizations_policy" "scp" {
  name    = "SCP"
  content = data.aws_iam_policy_document.scp.json
}
resource "aws_organizations_policy_attachment" "scp" {
  policy_id = aws_organizations_policy.scp.id
  target_id = module.ous.by_name_path["Level 1 OU/Level 2 OU/Level 3 OU"].id
}
```

### As a data source

```hcl
module "ous" {
  source = "nationalarchives/organizations-ous-by-path/aws"
  # It's recommended to explicitly constrain the acceptable version numbers to avoid unexpected or unwanted changes.
}

# Create a bucket and allow access from accounts within a specified OU.
data "aws_iam_policy_document" "bucket_policy" {
  statement {
    principals {
      type        = "AWS"
      identifiers = ["*"]
    }
    actions = [
      "s3:GetObject",
      "s3:ListBucket",
    ]
    resources = [
      aws_s3_bucket.bucket.arn,
      "${aws_s3_bucket.bucket.arn}/*",
    ]
    condition {
      test     = "ForAnyValue:StringEquals"
      variable = "aws:PrincipalOrgPaths"
      values   = [module.ous.by_name_path["Level 1 OU/Level 2 OU"].org_path]
    }
  }
}
resource "aws_s3_bucket" "bucket" {
  bucket_prefix = "bucket-"
}
resource "aws_s3_bucket_policy" "allow_access_from_another_account" {
  bucket = aws_s3_bucket.bucket.id
  policy = data.aws_iam_policy_document.bucket_policy.json
}
```

### Renaming and moving OUs (resource mode)

When the module is used as a **resource**, each OU is tracked by its full `name_path` (for example `Workloads/Application/Production`). This gives stable, readable addressing, but it has an important consequence:

> **Renaming an OU, or moving it to a different parent or depth, changes its `name_path` and therefore causes Terraform to _destroy and recreate_ the OU.**

Recreation has consequences on your infrastructure:

- AWS will **not** delete an OU that still contains accounts or child OUs, so the apply will **fail** for any non-empty OU.
- Even when recreation succeeds, the OU receives a **new id**. Anything that references the old id - Service Control Policy attachments, `aws:PrincipalOrgPaths` / `aws:ResourceOrgPaths` IAM conditions, etc. - must be updated.

To rename or move an OU without destroying it, tell Terraform the resource has simply moved to a new address using a [`moved` block](https://developer.hashicorp.com/terraform/language/modules/develop/refactoring) (or `terraform state mv`). For example, renaming `Application` to `Apps` under `Workloads`:

```hcl
moved {
  from = module.ous.module.resource[0].module.l2.aws_organizations_organizational_unit.ous["Workloads:::Application"]
  to   = module.ous.module.resource[0].module.l2.aws_organizations_organizational_unit.ous["Workloads:::Apps"]
}
```

Internally the module joins path segments with `:::`, so the `for_each` keys use that delimiter regardless of the `name_path_delimiter` you configure. Run `terraform plan` after adding the block to confirm the OU is being moved rather than replaced. Moving an OU to a **different depth** additionally changes the level sub-module (`l1`…`l5`), so adjust the `from`/`to` module paths accordingly.

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.10.0 |
| <a name="requirement_aws"></a> [aws](#requirement\_aws) | >= 4.55.0 |

## Providers

No providers.

## Modules

| Name | Source | Version |
|------|--------|---------|
| <a name="module_data"></a> [data](#module\_data) | ./modules/data | n/a |
| <a name="module_resource"></a> [resource](#module\_resource) | ./modules/resource | n/a |

## Resources

No resources.

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_cascading_tags_key"></a> [cascading\_tags\_key](#input\_cascading\_tags\_key) | A key that will be ignored within organization\_structure, and will instead be used to define a map of tags for the OU. These tags will cascade to child OUs if the same key isn't defined on a nested OU. | `string` | `"Vtags"` | no |
| <a name="input_include_child_accounts"></a> [include\_child\_accounts](#input\_include\_child\_accounts) | Include direct child AWS accounts in the output, increases the number of API calls when enabled. | `bool` | `false` | no |
| <a name="input_include_descendant_accounts"></a> [include\_descendant\_accounts](#input\_include\_descendant\_accounts) | Include descendant AWS accounts in the output, increases complexity when enabled. | `bool` | `false` | no |
| <a name="input_include_ou_tags"></a> [include\_ou\_tags](#input\_include\_ou\_tags) | Include tags for each OU in the output, increases the number of API calls when enabled. Has no effect when organization\_structure is provided. | `bool` | `false` | no |
| <a name="input_name_path_delimiter"></a> [name\_path\_delimiter](#input\_name\_path\_delimiter) | Delimiter used to join names in the name\_path attribute of each OU. | `string` | `"/"` | no |
| <a name="input_organization_id"></a> [organization\_id](#input\_organization\_id) | The ID of the AWS Organization. If not provided, the module will attempt to discover it using a data source. Has no effect when the module is used as a data source. | `string` | `null` | no |
| <a name="input_organization_root_id"></a> [organization\_root\_id](#input\_organization\_root\_id) | The Root ID of the AWS Organization. If not provided, the module will attempt to discover it using a data source. Has no effect when the module is used as a data source. | `string` | `null` | no |
| <a name="input_organization_structure"></a> [organization\_structure](#input\_organization\_structure) | The structure of OUs to manage as a map of maps. If not provided, this module will function as a data source. | `any` | `null` | no |
| <a name="input_static_tags_key"></a> [static\_tags\_key](#input\_static\_tags\_key) | A key that will be ignored within organization\_structure, and will instead be used to define a map of tags on the OU. | `string` | `"@tags"` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_by_id"></a> [by\_id](#output\_by\_id) | Map of OUs indexed by id. |
| <a name="output_by_name_path"></a> [by\_name\_path](#output\_by\_name\_path) | Map of OUs indexed by name\_path. |
| <a name="output_list"></a> [list](#output\_list) | List of OUs with added attributes name\_path and org\_path. |
<!-- END_TF_DOCS -->

## About The National Archives, UK

We are a non-ministerial department, and the official archive and publisher for the UK Government, and for England and Wales. We are the guardians of over 1,000 years of iconic national documents.

We are expert advisers in information and records management and are a cultural, academic and heritage institution. We fulfil a leadership role for the archive sector and work to secure the future of physical and digital records.

Find out more about [what we do](https://www.nationalarchives.gov.uk/about/our-role/what-we-do/).
