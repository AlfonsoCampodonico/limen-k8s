# limen-k8s

Kubernetes v1.36 types for [Limen](https://book.limen-lang.org): core/v1,
apps/v1, batch/v1, networking.k8s.io/v1, rbac.authorization.k8s.io/v1,
apiextensions.k8s.io/v1, policy/v1, autoscaling/v2, certificates.k8s.io/v1,
coordination.k8s.io/v1, node.k8s.io/v1, scheduling.k8s.io/v1,
discovery.k8s.io/v1, admissionregistration.k8s.io/v1 and storage.k8s.io/v1.
The package takes no capabilities.

It needs Limen 0.8.10 or later. In `limen.toml`:

```toml
[dependencies]
k8s = { git = "https://github.com/AlfonsoCampodonico/limen-k8s.git", tag = "v0.3.0" }
```

Each type has a constructor, which takes its required fields in order and
the others by name, and each kind has `path()`, where its object is in the
API. They meet the standard library's `kube` client through `json`:

```rust
use json
use k8s
use kube

fn settings(mut k: kube.Client) -> Result[Int, IoError] {
    let mut data = map()
    data["color"] = "blue"
    let c = k8s.config_map(metadata: Some(k8s.object_meta(name: Some("settings"))), data: Some(data))
    let (code, _) = k.apply(c.path(), "me", json.to_value(c))?
    Ok(code)
}
```

A field left out is `None` and is not sent, so server-side apply does not
claim it. `yaml.encode` of an object is the manifest a person would write,
without the fields left out.

Four types share a name with another group's and have their own group in
front: `DiscoveryEndpointPort`, `AdmissionServiceReference`,
`AdmissionWebhookClientConfig` and `StorageTokenRequest`. The plain names are
core's, apiextensions' and authentication's.

## Generating

`k8s.lmn` is generated from the Kubernetes OpenAPI v3 description. Do not
edit it; change `gen/gen.lmn` and run it:

```sh
limen run gen/gen.lmn --grant net=raw.githubusercontent.com --grant fs=. -- v1.36.0
```

## License

MIT or Apache-2.0, at your option.
