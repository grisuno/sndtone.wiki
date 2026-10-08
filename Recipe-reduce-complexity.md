# Recipe: Reduce File Complexity

Target hotspot: [`main.py`](https://github.com/grisuno/sndtone/blob/4359508d94edc157e0a328fa473d262ddf6a32b2/main.py)
(complexity 1.0, centrality 1.0)

1. Read dependents: `grep -n 'main.py' readmenator-agent/ARCHITECTURE*.md`
2. Extract functions/classes into new files in the same subsystem
3. Update imports
4. Regenerate: `readmenator .`
