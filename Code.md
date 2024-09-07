```
[dependencies]
nix = { version = "*", features = ["user", "fs"] }
erased-serde = "0.4.5"
serde = { version = "1.0.203", features = ["derive"] }
serde_json = "1.0.117"
```

```
// https://google.aip.dev/auth/4117#determining-the-subject-token-in-microsoft-azure-and-url-sourced-credentials
#[derive(Serialize)]
pub struct URLSourced {
    pub url: String,
    pub headers: HashMap<String, String>,
    #[serde(rename = "format")]
    pub format_spec: FormatSpec,
}

#[derive(Serialize)]
pub struct FormatSpec {
    pub r#type: String,
    pub subject_token_field_name: String,
}

impl Default for URLSourced {
    fn default() -> Self {
        Self {
            url: String::from("https://iam.BLAH.com/auth/v1/get-token?audience=gcp-wip.BLAH.com"),
            headers: HashMap::from([(String::from("X-IAM"), String::from("1"))]),
            format_spec: FormatSpec {
                r#type: String::from("json"),
                subject_token_field_name: String::from("access_token"),
            }
        }
    }
}

// https://google.aip.dev/auth/4117#determining-the-subject-token-in-executable-sourced-credentials
#[derive(Serialize)]
pub struct ExecutableSourced {
    pub executable: Executable,
}

#[derive(Serialize)]
pub struct Executable {
    pub command: String,
    pub timeout_millis: i32,
}

impl Default for ExecutableSourced {
    fn default() -> Self {
        Self {
            executable: Executable {
                command: String::from("/opt/bin/blah/blah/blah.sh https://blah.com/auth/v1/ext/get-token?audience=gcp-wip.BLAH.com"),
                timeout_millis: 6000,
            },
        }
    }
}

// Serialize doesn't work on Trait unless it is annotated with erased_serde
pub trait CredentialSourceTrait: erased_serde::Serialize {}
impl CredentialSourceTrait for URLSourced {}
impl CredentialSourceTrait for ExecutableSourced {}
serialize_trait_object!(CredentialSourceTrait);


fn _sourced_with(credentail_source_type: String) -> Result<Box<dyn CredentialSourceTrait>, String> {
    match credentail_source_type.as_str() {
        "URLSourced" => Ok(Box::new(URLSourced::default())),
        "ExecutableSourced" => Ok(Box::new(ExecutableSourced::default())),
        "" => Ok(Box::new(URLSourced::default())),
    _   => Err(format!("Invalid Credential Source Type: {}", credentail_source_type.as_str()))
    }
}
```