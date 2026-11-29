# ha-zabbix

Home Assistant integration (domain `zabbix`, replaces the built-in one) that brings Zabbix hosts, problems, items and alerts into HA and can publish HA states back to Zabbix. Public on GitHub (`nkcx/ha-zabbix`), installed through HACS. The companion `nkcx/ha-zabbix-alerts` sets up Zabbix to push alerts to this integration's webhook.

## Checks

CI (`.github/workflows/validate.yml`) runs these; run them before pushing:

- `pip install -r requirements_test.txt`
- `ruff check custom_components tests`, `ruff format --check custom_components tests`, `mypy`
- `python -m pytest tests -q --cov --cov-fail-under=95`
- `tests/test_contract.py` runs against a real Zabbix from `.github/zabbix/compose.yaml`

## Design rules

- **Build for every Zabbix user.** Defaults come from stock Zabbix (official templates, default config). Nick's homelab server is heavily customized: it's one test case, not the spec. Check stock behavior before picking a default.
- **Mirror Zabbix as it is.** The problem count is all problems, availability is what Zabbix reports, item names stay unchanged. Don't add severity thresholds, filters or other HA-side options that reinterpret Zabbix data: that's a Zabbix setting, not an HA setting. Tags exist only to limit how many entities get created, never to filter the view of Zabbix state.
- **Use libraries that fit cleanly.** Prefer a maintained library (such as `zabbix-utils`) over hand-rolled code, but don't force one in. If it needs private attribute access, monkeypatching, executor wrappers around blocking constructors or disabled safety checks, say so and recommend the cleaner option.

## Testing against Nick's Zabbix and HA

Test data in Nick's production Zabbix and Home Assistant (templates, hosts, published items) is fine, as long as all of it can be removed afterwards. He doesn't want HA data in Zabbix long term. Never modify objects that were there before, such as his own "Home Assistant" template (id 10622). Every test plan that touches his Zabbix or HA ends with a cleanup step that removes what it created and checks that the pre-existing objects are unchanged. (2026-09-29: a test import merged into his existing template.)
