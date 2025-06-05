With the release of PrestaShop 9 we introduce a new versioning convention for PrestaShop Classic.

## Guidelines

The PrestaShop Classic distribution has its own internal evolution apart from the Core basis and it can evolve even when no release of the core is done. This is why this new versioning logic allows user to understand what version of PrestaShop Core is used as well as the evolution of Classic specific content.

## Our idea is to use a 5 number versioning: `A.B.C-classic-D.E`

- A is the major version of the Core contained in this Classic build
- B is the minor version of the Core contained in this Classic build
- C is the patch version of the Core contained in this Classic build
- D is the major version of the Classic distribution
- E is the minor version of the Classic distribution

Note: The stability of the version is appended at the end of A.B.C-classic-D.E (ex: `9.0.0-classic-1.0-beta.2`, `9.0.0-classic-1.0-rc.1`...)

## This version number changes like this

- the `A.B.C` part matches the Core version, when a new Core version is released a new classic distribution must follow, even if the modules do not require updates
- the major part `D` increases when a new version of Classic is built, if:
    - a new module was added in the package
    - a module was removed from the package
    - a module version was bumped to a new minor or major version
- the minor part `E` increases when classic modules are updated with patch versions

Note: the `A.B.C` part can evolve without the `C.D` part evolving, and vice-versa. However, when the `A.B.C` part requires to be updated it is a good opportunity to update the patch versions of the modules, resulting in an update of the `C.D` part at the same time.

Finally the Classic distribution version starts at `1.0`, when a **major version** of the core is released, the classic versioning can be reset to `1.0` .

### Examples

Update event | Resulting classic version release
-- | --
PrestaShop 9.0.0 is released, with fixed list of modules (ex: PS Checkout v4.2.1, PS MBO v8.0.2 and PS EventBus 11.4.16) | 9.0.0-classic-1.0
New version of PS Checkout v4.2.2 | 9.0.0-classic-1.1
PS MBO v8.1.0 is released | 9.0.0-classic-2.0
PrestaShop 9.0.1 is released and a new version of PS EventBus 11.4.18 is available | 9.0.1-classic-2.1
PS Checkout v5.0.0 is released | 9.0.1-classic-3.0
PrestaShop 9.0.2 is released and PS MBO is removed from the classic distribution | 9.0.2-classic-4.0
PrestaShop 9.1.0 is released and PS Checkout and Event bus have new versions | 9.1.0-classic-4.1
PS Checkout v5.0.1 is released | 9.1.0-classic-4.2
PrestaShop 10.0 is released | 10.0.0-classic-1.0
