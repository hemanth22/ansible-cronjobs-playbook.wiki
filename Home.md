Welcome to the ansible-cronjobs-playbook wiki!

## Ansible test logs

```logs
2025-08-01T03:51:28.0084634Z Current runner version: '2.327.1'
2025-08-01T03:51:28.0118382Z ##[group]Runner Image Provisioner
2025-08-01T03:51:28.0119715Z Hosted Compute Agent
2025-08-01T03:51:28.0120881Z Version: 20250711.363
2025-08-01T03:51:28.0121868Z Commit: 6785254374ce925a23743850c1cb91912ce5c14c
2025-08-01T03:51:28.0123216Z Build Date: 2025-07-11T20:04:25Z
2025-08-01T03:51:28.0124268Z ##[endgroup]
2025-08-01T03:51:28.0125069Z ##[group]Operating System
2025-08-01T03:51:28.0126147Z Ubuntu
2025-08-01T03:51:28.0126883Z 24.04.2
2025-08-01T03:51:28.0127616Z LTS
2025-08-01T03:51:28.0128511Z ##[endgroup]
2025-08-01T03:51:28.0129430Z ##[group]Runner Image
2025-08-01T03:51:28.0130537Z Image: ubuntu-24.04
2025-08-01T03:51:28.0131633Z Version: 20250728.1.0
2025-08-01T03:51:28.0133456Z Included Software: https://github.com/actions/runner-images/blob/ubuntu24/20250728.1/images/ubuntu/Ubuntu2404-Readme.md
2025-08-01T03:51:28.0136249Z Image Release: https://github.com/actions/runner-images/releases/tag/ubuntu24%2F20250728.1
2025-08-01T03:51:28.0137927Z ##[endgroup]
2025-08-01T03:51:28.0139685Z ##[group]GITHUB_TOKEN Permissions
2025-08-01T03:51:28.0142919Z Contents: read
2025-08-01T03:51:28.0143966Z Metadata: read
2025-08-01T03:51:28.0144782Z ##[endgroup]
2025-08-01T03:51:28.0147693Z Secret source: Actions
2025-08-01T03:51:28.0149720Z Prepare workflow directory
2025-08-01T03:51:28.0623474Z Prepare all required actions
2025-08-01T03:51:28.0682800Z Getting action download info
2025-08-01T03:51:28.2765273Z ##[group]Download immutable action package 'actions/checkout@v4'
2025-08-01T03:51:28.2766318Z Version: 4.2.2
2025-08-01T03:51:28.2767302Z Digest: sha256:ccb2698953eaebd21c7bf6268a94f9c26518a7e38e27e0b83c1fe1ad049819b1
2025-08-01T03:51:28.2768643Z Source commit SHA: 11bd71901bbe5b1630ceea73d27597364c9af683
2025-08-01T03:51:28.2769376Z ##[endgroup]
2025-08-01T03:51:28.3762215Z ##[group]Download immutable action package 'actions/setup-python@v3'
2025-08-01T03:51:28.3763045Z Version: 3.1.4
2025-08-01T03:51:28.3763784Z Digest: sha256:c38760e8593fa88d59adc0ce68544ff9cd0355b44f44bcfe40b2d626bb6f1420
2025-08-01T03:51:28.3764884Z Source commit SHA: 3542bca2639a428e1796aaa6a2ffef0c0f575566
2025-08-01T03:51:28.3765554Z ##[endgroup]
2025-08-01T03:51:28.5587809Z Complete job name: build
2025-08-01T03:51:28.6278636Z ##[group]Run actions/checkout@v4
2025-08-01T03:51:28.6279597Z with:
2025-08-01T03:51:28.6280262Z   repository: hemanth22/ansible-cronjobs-playbook
2025-08-01T03:51:28.6281061Z   token: ***
2025-08-01T03:51:28.6281514Z   ssh-strict: true
2025-08-01T03:51:28.6281931Z   ssh-user: git
2025-08-01T03:51:28.6282353Z   persist-credentials: true
2025-08-01T03:51:28.6282810Z   clean: true
2025-08-01T03:51:28.6283228Z   sparse-checkout-cone-mode: true
2025-08-01T03:51:28.6283727Z   fetch-depth: 1
2025-08-01T03:51:28.6284134Z   fetch-tags: false
2025-08-01T03:51:28.6284553Z   show-progress: true
2025-08-01T03:51:28.6284972Z   lfs: false
2025-08-01T03:51:28.6285369Z   submodules: false
2025-08-01T03:51:28.6285795Z   set-safe-directory: true
2025-08-01T03:51:28.6286494Z ##[endgroup]
2025-08-01T03:51:28.7337668Z Syncing repository: hemanth22/ansible-cronjobs-playbook
2025-08-01T03:51:28.7339476Z ##[group]Getting Git version info
2025-08-01T03:51:28.7340711Z Working directory is '/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook'
2025-08-01T03:51:28.7341922Z [command]/usr/bin/git version
2025-08-01T03:51:28.7392314Z git version 2.50.1
2025-08-01T03:51:28.7418544Z ##[endgroup]
2025-08-01T03:51:28.7433940Z Temporarily overriding HOME='/home/runner/work/_temp/1f9b9101-15f2-4f8d-8256-0c180bf47ff3' before making global git config changes
2025-08-01T03:51:28.7436324Z Adding repository directory to the temporary git global config as a safe directory
2025-08-01T03:51:28.7447567Z [command]/usr/bin/git config --global --add safe.directory /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook
2025-08-01T03:51:28.7482394Z Deleting the contents of '/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook'
2025-08-01T03:51:28.7485463Z ##[group]Initializing the repository
2025-08-01T03:51:28.7490816Z [command]/usr/bin/git init /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook
2025-08-01T03:51:28.7560949Z hint: Using 'master' as the name for the initial branch. This default branch name
2025-08-01T03:51:28.7562315Z hint: is subject to change. To configure the initial branch name to use in all
2025-08-01T03:51:28.7563492Z hint: of your new repositories, which will suppress this warning, call:
2025-08-01T03:51:28.7564516Z hint:
2025-08-01T03:51:28.7565044Z hint: 	git config --global init.defaultBranch <name>
2025-08-01T03:51:28.7566072Z hint:
2025-08-01T03:51:28.7567070Z hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
2025-08-01T03:51:28.7568688Z hint: 'development'. The just-created branch can be renamed via this command:
2025-08-01T03:51:28.7570196Z hint:
2025-08-01T03:51:28.7570959Z hint: 	git branch -m <name>
2025-08-01T03:51:28.7571750Z hint:
2025-08-01T03:51:28.7572756Z hint: Disable this message with "git config set advice.defaultBranchName false"
2025-08-01T03:51:28.7574901Z Initialized empty Git repository in /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/.git/
2025-08-01T03:51:28.7578263Z [command]/usr/bin/git remote add origin https://github.com/hemanth22/ansible-cronjobs-playbook
2025-08-01T03:51:28.7608975Z ##[endgroup]
2025-08-01T03:51:28.7610422Z ##[group]Disabling automatic garbage collection
2025-08-01T03:51:28.7613861Z [command]/usr/bin/git config --local gc.auto 0
2025-08-01T03:51:28.7642191Z ##[endgroup]
2025-08-01T03:51:28.7642877Z ##[group]Setting up auth
2025-08-01T03:51:28.7648435Z [command]/usr/bin/git config --local --name-only --get-regexp core\.sshCommand
2025-08-01T03:51:28.7677302Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'core\.sshCommand' && git config --local --unset-all 'core.sshCommand' || :"
2025-08-01T03:51:28.7943413Z [command]/usr/bin/git config --local --name-only --get-regexp http\.https\:\/\/github\.com\/\.extraheader
2025-08-01T03:51:28.7972753Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'http\.https\:\/\/github\.com\/\.extraheader' && git config --local --unset-all 'http.https://github.com/.extraheader' || :"
2025-08-01T03:51:28.8189453Z [command]/usr/bin/git config --local http.https://github.com/.extraheader AUTHORIZATION: basic ***
2025-08-01T03:51:28.8224260Z ##[endgroup]
2025-08-01T03:51:28.8225076Z ##[group]Fetching the repository
2025-08-01T03:51:28.8245162Z [command]/usr/bin/git -c protocol.version=2 fetch --no-tags --prune --no-recurse-submodules --depth=1 origin +05bb551a00fe4ede9dce159df0f825292cba6566:refs/remotes/origin/main
2025-08-01T03:51:28.9706223Z From https://github.com/hemanth22/ansible-cronjobs-playbook
2025-08-01T03:51:28.9707695Z  * [new ref]         05bb551a00fe4ede9dce159df0f825292cba6566 -> origin/main
2025-08-01T03:51:28.9735635Z ##[endgroup]
2025-08-01T03:51:28.9736869Z ##[group]Determining the checkout info
2025-08-01T03:51:28.9738119Z ##[endgroup]
2025-08-01T03:51:28.9743466Z [command]/usr/bin/git sparse-checkout disable
2025-08-01T03:51:28.9784303Z [command]/usr/bin/git config --local --unset-all extensions.worktreeConfig
2025-08-01T03:51:28.9811562Z ##[group]Checking out the ref
2025-08-01T03:51:28.9814881Z [command]/usr/bin/git checkout --progress --force -B main refs/remotes/origin/main
2025-08-01T03:51:28.9857362Z Switched to a new branch 'main'
2025-08-01T03:51:28.9861524Z branch 'main' set up to track 'origin/main'.
2025-08-01T03:51:28.9867888Z ##[endgroup]
2025-08-01T03:51:28.9902668Z [command]/usr/bin/git log -1 --format=%H
2025-08-01T03:51:28.9925083Z 05bb551a00fe4ede9dce159df0f825292cba6566
2025-08-01T03:51:29.0178560Z ##[group]Run actions/setup-python@v3
2025-08-01T03:51:29.0179496Z with:
2025-08-01T03:51:29.0180330Z   python-version: 3.10
2025-08-01T03:51:29.0181289Z   token: ***
2025-08-01T03:51:29.0181925Z ##[endgroup]
2025-08-01T03:51:29.1348887Z Successfully setup CPython (3.10.18)
2025-08-01T03:51:29.1460642Z ##[group]Run python -m pip install --upgrade pip
2025-08-01T03:51:29.1461394Z [36;1mpython -m pip install --upgrade pip[0m
2025-08-01T03:51:29.1461988Z [36;1mpip install flake8 pytest ansible[0m
2025-08-01T03:51:29.1462720Z [36;1mif [ -f requirements.txt ]; then pip install -r requirements.txt; fi[0m
2025-08-01T03:51:29.1502464Z shell: /usr/bin/bash -e {0}
2025-08-01T03:51:29.1502952Z env:
2025-08-01T03:51:29.1503444Z   pythonLocation: /opt/hostedtoolcache/Python/3.10.18/x64
2025-08-01T03:51:29.1504160Z   LD_LIBRARY_PATH: /opt/hostedtoolcache/Python/3.10.18/x64/lib
2025-08-01T03:51:29.1504775Z ##[endgroup]
2025-08-01T03:51:30.0666234Z Requirement already satisfied: pip in /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages (25.1.1)
2025-08-01T03:51:30.1472669Z Collecting pip
2025-08-01T03:51:30.1871409Z   Downloading pip-25.2-py3-none-any.whl.metadata (4.7 kB)
2025-08-01T03:51:30.1949516Z Downloading pip-25.2-py3-none-any.whl (1.8 MB)
2025-08-01T03:51:30.2279672Z    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 1.8/1.8 MB 90.0 MB/s eta 0:00:00
2025-08-01T03:51:30.2651595Z Installing collected packages: pip
2025-08-01T03:51:30.2653335Z   Attempting uninstall: pip
2025-08-01T03:51:30.2658924Z     Found existing installation: pip 25.1.1
2025-08-01T03:51:30.3161195Z     Uninstalling pip-25.1.1:
2025-08-01T03:51:30.3222591Z       Successfully uninstalled pip-25.1.1
2025-08-01T03:51:31.0855140Z Successfully installed pip-25.2
2025-08-01T03:51:31.6172539Z Collecting flake8
2025-08-01T03:51:31.6507241Z   Downloading flake8-7.3.0-py2.py3-none-any.whl.metadata (3.8 kB)
2025-08-01T03:51:31.6978041Z Collecting pytest
2025-08-01T03:51:31.7019222Z   Downloading pytest-8.4.1-py3-none-any.whl.metadata (7.7 kB)
2025-08-01T03:51:31.7599199Z Collecting ansible
2025-08-01T03:51:31.7636681Z   Downloading ansible-10.7.0-py3-none-any.whl.metadata (8.0 kB)
2025-08-01T03:51:31.7762006Z Collecting mccabe<0.8.0,>=0.7.0 (from flake8)
2025-08-01T03:51:31.7798310Z   Downloading mccabe-0.7.0-py2.py3-none-any.whl.metadata (5.0 kB)
2025-08-01T03:51:31.7941399Z Collecting pycodestyle<2.15.0,>=2.14.0 (from flake8)
2025-08-01T03:51:31.7977155Z   Downloading pycodestyle-2.14.0-py2.py3-none-any.whl.metadata (4.5 kB)
2025-08-01T03:51:31.8127845Z Collecting pyflakes<3.5.0,>=3.4.0 (from flake8)
2025-08-01T03:51:31.8164498Z   Downloading pyflakes-3.4.0-py2.py3-none-any.whl.metadata (3.5 kB)
2025-08-01T03:51:31.8323700Z Collecting exceptiongroup>=1 (from pytest)
2025-08-01T03:51:31.8357610Z   Downloading exceptiongroup-1.3.0-py3-none-any.whl.metadata (6.7 kB)
2025-08-01T03:51:31.8470751Z Collecting iniconfig>=1 (from pytest)
2025-08-01T03:51:31.8505057Z   Downloading iniconfig-2.1.0-py3-none-any.whl.metadata (2.7 kB)
2025-08-01T03:51:31.8694687Z Collecting packaging>=20 (from pytest)
2025-08-01T03:51:31.8729120Z   Downloading packaging-25.0-py3-none-any.whl.metadata (3.3 kB)
2025-08-01T03:51:31.8881461Z Collecting pluggy<2,>=1.5 (from pytest)
2025-08-01T03:51:31.8920691Z   Downloading pluggy-1.6.0-py3-none-any.whl.metadata (4.8 kB)
2025-08-01T03:51:31.9174023Z Collecting pygments>=2.7.2 (from pytest)
2025-08-01T03:51:31.9210946Z   Downloading pygments-2.19.2-py3-none-any.whl.metadata (2.5 kB)
2025-08-01T03:51:31.9385624Z Collecting tomli>=1 (from pytest)
2025-08-01T03:51:31.9419581Z   Downloading tomli-2.2.1-py3-none-any.whl.metadata (10 kB)
2025-08-01T03:51:31.9895724Z Collecting ansible-core~=2.17.7 (from ansible)
2025-08-01T03:51:31.9935753Z   Downloading ansible_core-2.17.13-py3-none-any.whl.metadata (7.0 kB)
2025-08-01T03:51:32.0126161Z Collecting jinja2>=3.0.0 (from ansible-core~=2.17.7->ansible)
2025-08-01T03:51:32.0159704Z   Downloading jinja2-3.1.6-py3-none-any.whl.metadata (2.9 kB)
2025-08-01T03:51:32.0574728Z Collecting PyYAML>=5.1 (from ansible-core~=2.17.7->ansible)
2025-08-01T03:51:32.0610995Z   Downloading PyYAML-6.0.2-cp310-cp310-manylinux_2_17_x86_64.manylinux2014_x86_64.whl.metadata (2.1 kB)
2025-08-01T03:51:32.2656401Z Collecting cryptography (from ansible-core~=2.17.7->ansible)
2025-08-01T03:51:32.2700234Z   Downloading cryptography-45.0.5-cp37-abi3-manylinux_2_34_x86_64.whl.metadata (5.7 kB)
2025-08-01T03:51:32.2928078Z Collecting resolvelib<1.1.0,>=0.5.3 (from ansible-core~=2.17.7->ansible)
2025-08-01T03:51:32.2961693Z   Downloading resolvelib-1.0.1-py2.py3-none-any.whl.metadata (4.0 kB)
2025-08-01T03:51:32.3187881Z Collecting typing-extensions>=4.6.0 (from exceptiongroup>=1->pytest)
2025-08-01T03:51:32.3222699Z   Downloading typing_extensions-4.14.1-py3-none-any.whl.metadata (3.0 kB)
2025-08-01T03:51:32.3824734Z Collecting MarkupSafe>=2.0 (from jinja2>=3.0.0->ansible-core~=2.17.7->ansible)
2025-08-01T03:51:32.3894770Z   Downloading MarkupSafe-3.0.2-cp310-cp310-manylinux_2_17_x86_64.manylinux2014_x86_64.whl.metadata (4.0 kB)
2025-08-01T03:51:32.5371374Z Collecting cffi>=1.14 (from cryptography->ansible-core~=2.17.7->ansible)
2025-08-01T03:51:32.5410320Z   Downloading cffi-1.17.1-cp310-cp310-manylinux_2_17_x86_64.manylinux2014_x86_64.whl.metadata (1.5 kB)
2025-08-01T03:51:32.5538904Z Collecting pycparser (from cffi>=1.14->cryptography->ansible-core~=2.17.7->ansible)
2025-08-01T03:51:32.5572528Z   Downloading pycparser-2.22-py3-none-any.whl.metadata (943 bytes)
2025-08-01T03:51:32.5655909Z Downloading flake8-7.3.0-py2.py3-none-any.whl (57 kB)
2025-08-01T03:51:32.5727627Z Downloading mccabe-0.7.0-py2.py3-none-any.whl (7.3 kB)
2025-08-01T03:51:32.5785523Z Downloading pycodestyle-2.14.0-py2.py3-none-any.whl (31 kB)
2025-08-01T03:51:32.5846377Z Downloading pyflakes-3.4.0-py2.py3-none-any.whl (63 kB)
2025-08-01T03:51:32.5904301Z Downloading pytest-8.4.1-py3-none-any.whl (365 kB)
2025-08-01T03:51:32.5992060Z Downloading pluggy-1.6.0-py3-none-any.whl (20 kB)
2025-08-01T03:51:32.6047480Z Downloading ansible-10.7.0-py3-none-any.whl (51.6 MB)
2025-08-01T03:51:32.9352273Z    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 51.6/51.6 MB 156.9 MB/s  0:00:00
2025-08-01T03:51:32.9407549Z Downloading ansible_core-2.17.13-py3-none-any.whl (2.2 MB)
2025-08-01T03:51:32.9766734Z    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2.2/2.2 MB 60.4 MB/s  0:00:00
2025-08-01T03:51:32.9809391Z Downloading resolvelib-1.0.1-py2.py3-none-any.whl (17 kB)
2025-08-01T03:51:33.0039588Z Downloading exceptiongroup-1.3.0-py3-none-any.whl (16 kB)
2025-08-01T03:51:33.0106819Z Downloading iniconfig-2.1.0-py3-none-any.whl (6.0 kB)
2025-08-01T03:51:33.0164214Z Downloading jinja2-3.1.6-py3-none-any.whl (134 kB)
2025-08-01T03:51:33.0225682Z Downloading MarkupSafe-3.0.2-cp310-cp310-manylinux_2_17_x86_64.manylinux2014_x86_64.whl (20 kB)
2025-08-01T03:51:33.0296552Z Downloading packaging-25.0-py3-none-any.whl (66 kB)
2025-08-01T03:51:33.0361353Z Downloading pygments-2.19.2-py3-none-any.whl (1.2 MB)
2025-08-01T03:51:33.0451710Z    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 1.2/1.2 MB 147.4 MB/s  0:00:00
2025-08-01T03:51:33.0485668Z Downloading PyYAML-6.0.2-cp310-cp310-manylinux_2_17_x86_64.manylinux2014_x86_64.whl (751 kB)
2025-08-01T03:51:33.0548173Z    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 751.2/751.2 kB 122.8 MB/s  0:00:00
2025-08-01T03:51:33.0586356Z Downloading tomli-2.2.1-py3-none-any.whl (14 kB)
2025-08-01T03:51:33.0647750Z Downloading typing_extensions-4.14.1-py3-none-any.whl (43 kB)
2025-08-01T03:51:33.0716388Z Downloading cryptography-45.0.5-cp37-abi3-manylinux_2_34_x86_64.whl (4.4 MB)
2025-08-01T03:51:33.0956837Z    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 4.4/4.4 MB 195.7 MB/s  0:00:00
2025-08-01T03:51:33.1001645Z Downloading cffi-1.17.1-cp310-cp310-manylinux_2_17_x86_64.manylinux2014_x86_64.whl (446 kB)
2025-08-01T03:51:33.1099479Z Downloading pycparser-2.22-py3-none-any.whl (117 kB)
2025-08-01T03:51:33.5037495Z Installing collected packages: resolvelib, typing-extensions, tomli, PyYAML, pygments, pyflakes, pycparser, pycodestyle, pluggy, packaging, mccabe, MarkupSafe, iniconfig, jinja2, flake8, exceptiongroup, cffi, pytest, cryptography, ansible-core, ansible
2025-08-01T03:51:55.0739082Z 
2025-08-01T03:51:55.0782230Z Successfully installed MarkupSafe-3.0.2 PyYAML-6.0.2 ansible-10.7.0 ansible-core-2.17.13 cffi-1.17.1 cryptography-45.0.5 exceptiongroup-1.3.0 flake8-7.3.0 iniconfig-2.1.0 jinja2-3.1.6 mccabe-0.7.0 packaging-25.0 pluggy-1.6.0 pycodestyle-2.14.0 pycparser-2.22 pyflakes-3.4.0 pygments-2.19.2 pytest-8.4.1 resolvelib-1.0.1 tomli-2.2.1 typing-extensions-4.14.1
2025-08-01T03:51:55.1715713Z ##[group]Run ansible-playbook -vvvvv cronjob_jobs.yaml --tags deploy
2025-08-01T03:51:55.1716201Z [36;1mansible-playbook -vvvvv cronjob_jobs.yaml --tags deploy[0m
2025-08-01T03:51:55.1745499Z shell: /usr/bin/bash -e {0}
2025-08-01T03:51:55.1745717Z env:
2025-08-01T03:51:55.1745949Z   pythonLocation: /opt/hostedtoolcache/Python/3.10.18/x64
2025-08-01T03:51:55.1746315Z   LD_LIBRARY_PATH: /opt/hostedtoolcache/Python/3.10.18/x64/lib
2025-08-01T03:51:55.1746598Z ##[endgroup]
2025-08-01T03:51:55.8711874Z [WARNING]: No inventory was parsed, only implicit localhost is available
2025-08-01T03:51:55.8738038Z [WARNING]: provided hosts list is empty, only localhost is available. Note that
2025-08-01T03:51:55.8738860Z the implicit localhost does not match 'all'
2025-08-01T03:51:56.0184930Z ansible-playbook [core 2.17.13]
2025-08-01T03:51:56.0185542Z   config file = None
2025-08-01T03:51:56.0186416Z   configured module search path = ['/home/runner/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
2025-08-01T03:51:56.0187415Z   ansible python module location = /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible
2025-08-01T03:51:56.0188151Z   ansible collection location = /home/runner/.ansible/collections:/usr/share/ansible/collections
2025-08-01T03:51:56.0188785Z   executable location = /opt/hostedtoolcache/Python/3.10.18/x64/bin/ansible-playbook
2025-08-01T03:51:56.0189416Z   python version = 3.10.18 (main, Jun  4 2025, 04:04:42) [GCC 13.3.0] (/opt/hostedtoolcache/Python/3.10.18/x64/bin/python)
2025-08-01T03:51:56.0190222Z   jinja version = 3.1.6
2025-08-01T03:51:56.0190435Z   libyaml = True
2025-08-01T03:51:56.0190650Z No config file found; using defaults
2025-08-01T03:51:56.0190918Z setting up inventory plugins
2025-08-01T03:51:56.0191184Z Loading collection ansible.builtin from 
2025-08-01T03:51:56.0191644Z host_list declined parsing /etc/ansible/hosts as it did not pass its verify_file() method
2025-08-01T03:51:56.0192251Z Skipping due to inventory source not existing or not being readable by the current user
2025-08-01T03:51:56.0192837Z script declined parsing /etc/ansible/hosts as it did not pass its verify_file() method
2025-08-01T03:51:56.0193423Z auto declined parsing /etc/ansible/hosts as it did not pass its verify_file() method
2025-08-01T03:51:56.0194001Z Skipping due to inventory source not existing or not being readable by the current user
2025-08-01T03:51:56.0194569Z yaml declined parsing /etc/ansible/hosts as it did not pass its verify_file() method
2025-08-01T03:51:56.0195138Z Skipping due to inventory source not existing or not being readable by the current user
2025-08-01T03:51:56.0195696Z ini declined parsing /etc/ansible/hosts as it did not pass its verify_file() method
2025-08-01T03:51:56.0196260Z Skipping due to inventory source not existing or not being readable by the current user
2025-08-01T03:51:56.0196843Z toml declined parsing /etc/ansible/hosts as it did not pass its verify_file() method
2025-08-01T03:51:56.0261918Z Loading callback plugin default of type stdout, v2.0 from /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/plugins/callback/default.py
2025-08-01T03:51:56.0262627Z Attempting to use 'default' callback.
2025-08-01T03:51:56.0263003Z Skipping callback 'default', as we already have a stdout callback.
2025-08-01T03:51:56.0263380Z Attempting to use 'junit' callback.
2025-08-01T03:51:56.0263642Z Attempting to use 'minimal' callback.
2025-08-01T03:51:56.0264009Z Skipping callback 'minimal', as we already have a stdout callback.
2025-08-01T03:51:56.0264346Z Attempting to use 'oneline' callback.
2025-08-01T03:51:56.0264657Z Skipping callback 'oneline', as we already have a stdout callback.
2025-08-01T03:51:56.0264971Z Attempting to use 'tree' callback.
2025-08-01T03:51:56.0265129Z 
2025-08-01T03:51:56.0265532Z PLAYBOOK: cronjob_jobs.yaml ****************************************************
2025-08-01T03:51:56.0265884Z Positional arguments: cronjob_jobs.yaml
2025-08-01T03:51:56.0266119Z verbosity: 5
2025-08-01T03:51:56.0266462Z connection: ssh
2025-08-01T03:51:56.0266662Z become_method: sudo
2025-08-01T03:51:56.0266842Z tags: ('deploy',)
2025-08-01T03:51:56.0267027Z inventory: ('/etc/ansible/hosts',)
2025-08-01T03:51:56.0267246Z forks: 5
2025-08-01T03:51:56.0267416Z 1 plays in cronjob_jobs.yaml
2025-08-01T03:51:56.0267884Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:51:56.0268575Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:51:56.0269280Z Read vars_file 'vars.yaml'
2025-08-01T03:51:56.0269911Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:51:56.0270774Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:51:56.0271235Z Read vars_file 'vars.yaml'
2025-08-01T03:51:56.0271662Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:51:56.0272340Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:51:56.0272781Z Read vars_file 'vars.yaml'
2025-08-01T03:51:56.0272906Z 
2025-08-01T03:51:56.0273075Z PLAY [deployment of cronjobs] **************************************************
2025-08-01T03:51:56.0273622Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:51:56.0274278Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:51:56.0274718Z Read vars_file 'vars.yaml'
2025-08-01T03:51:56.0274842Z 
2025-08-01T03:51:56.0275006Z TASK [Check if directory exists] ***********************************************
2025-08-01T03:51:56.0275538Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:10
2025-08-01T03:51:56.3022358Z <127.0.0.1> ESTABLISH LOCAL CONNECTION FOR USER: runner
2025-08-01T03:51:56.3022984Z <127.0.0.1> EXEC /bin/sh -c 'echo ~runner && sleep 0'
2025-08-01T03:51:56.3024811Z <127.0.0.1> EXEC /bin/sh -c '( umask 77 && mkdir -p "` echo /home/runner/.ansible/tmp `"&& mkdir "` echo /home/runner/.ansible/tmp/ansible-tmp-1754020316.042102-2120-17349630692597 `" && echo ansible-tmp-1754020316.042102-2120-17349630692597="` echo /home/runner/.ansible/tmp/ansible-tmp-1754020316.042102-2120-17349630692597 `" ) && sleep 0'
2025-08-01T03:51:56.3026152Z Including module_utils file ansible/__init__.py
2025-08-01T03:51:56.3026545Z Including module_utils file ansible/module_utils/__init__.py
2025-08-01T03:51:56.3026970Z Including module_utils file ansible/module_utils/basic.py
2025-08-01T03:51:56.3027391Z Including module_utils file ansible/module_utils/_text.py
2025-08-01T03:51:56.3027812Z Including module_utils file ansible/module_utils/common/_utils.py
2025-08-01T03:51:56.3028278Z Including module_utils file ansible/module_utils/common/__init__.py
2025-08-01T03:51:56.3028742Z Including module_utils file ansible/module_utils/common/arg_spec.py
2025-08-01T03:51:56.3029181Z Including module_utils file ansible/module_utils/common/file.py
2025-08-01T03:51:56.3029629Z Including module_utils file ansible/module_utils/common/locale.py
2025-08-01T03:51:56.3030381Z Including module_utils file ansible/module_utils/common/parameters.py
2025-08-01T03:51:56.3030897Z Including module_utils file ansible/module_utils/common/collections.py
2025-08-01T03:51:56.3031386Z Including module_utils file ansible/module_utils/common/process.py
2025-08-01T03:51:56.3031851Z Including module_utils file ansible/module_utils/common/sys_info.py
2025-08-01T03:51:56.3032341Z Including module_utils file ansible/module_utils/common/text/converters.py
2025-08-01T03:51:56.3033077Z Including module_utils file ansible/module_utils/common/text/__init__.py
2025-08-01T03:51:56.3033725Z Including module_utils file ansible/module_utils/common/text/formatters.py
2025-08-01T03:51:56.3034235Z Including module_utils file ansible/module_utils/common/validation.py
2025-08-01T03:51:56.3034712Z Including module_utils file ansible/module_utils/common/warnings.py
2025-08-01T03:51:56.3035175Z Including module_utils file ansible/module_utils/compat/selinux.py
2025-08-01T03:51:56.3035589Z Including module_utils file ansible/module_utils/compat/__init__.py
2025-08-01T03:51:56.3035985Z Including module_utils file ansible/module_utils/distro/__init__.py
2025-08-01T03:51:56.3036368Z Including module_utils file ansible/module_utils/distro/_distro.py
2025-08-01T03:51:56.3036740Z Including module_utils file ansible/module_utils/errors.py
2025-08-01T03:51:56.3037141Z Including module_utils file ansible/module_utils/parsing/convert_bool.py
2025-08-01T03:51:56.3037573Z Including module_utils file ansible/module_utils/parsing/__init__.py
2025-08-01T03:51:56.3037972Z Including module_utils file ansible/module_utils/pycompat24.py
2025-08-01T03:51:56.3038361Z Including module_utils file ansible/module_utils/six/__init__.py
2025-08-01T03:51:56.3038909Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/stat.py
2025-08-01T03:51:56.3040026Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-2115ijrfxunv/tmp_dl1kt9y TO /home/runner/.ansible/tmp/ansible-tmp-1754020316.042102-2120-17349630692597/AnsiballZ_stat.py
2025-08-01T03:51:56.3041457Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754020316.042102-2120-17349630692597/ /home/runner/.ansible/tmp/ansible-tmp-1754020316.042102-2120-17349630692597/AnsiballZ_stat.py && sleep 0'
2025-08-01T03:51:56.3043113Z <127.0.0.1> EXEC /bin/sh -c 'sudo -H -S -n  -u root /bin/sh -c '"'"'echo BECOME-SUCCESS-wjddjwpnyictjbkwhqjkqkeumbjnoiuj ; /opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754020316.042102-2120-17349630692597/AnsiballZ_stat.py'"'"' && sleep 0'
2025-08-01T03:51:56.3044374Z <127.0.0.1> EXEC /bin/sh -c 'rm -f -r /home/runner/.ansible/tmp/ansible-tmp-1754020316.042102-2120-17349630692597/ > /dev/null 2>&1 && sleep 0'
2025-08-01T03:51:56.3044877Z ok: [localhost] => {
2025-08-01T03:51:56.3045073Z     "changed": false,
2025-08-01T03:51:56.3045251Z     "invocation": {
2025-08-01T03:51:56.3045435Z         "module_args": {
2025-08-01T03:51:56.3045647Z             "checksum_algorithm": "sha1",
2025-08-01T03:51:56.3045894Z             "follow": false,
2025-08-01T03:51:56.3046100Z             "get_attributes": true,
2025-08-01T03:51:56.3046329Z             "get_checksum": true,
2025-08-01T03:51:56.3046551Z             "get_mime": true,
2025-08-01T03:51:56.3046763Z             "path": "/tmp/CHG123456789"
2025-08-01T03:51:56.3046990Z         }
2025-08-01T03:51:56.3047132Z     },
2025-08-01T03:51:56.3047284Z     "stat": {
2025-08-01T03:51:56.3047451Z         "exists": false
2025-08-01T03:51:56.3047632Z     }
2025-08-01T03:51:56.3047926Z }
2025-08-01T03:51:56.3048649Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:51:56.3049360Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:51:56.3050090Z Read vars_file 'vars.yaml'
2025-08-01T03:51:56.3050234Z 
2025-08-01T03:51:56.3050419Z TASK [Show result if directory exists] *****************************************
2025-08-01T03:51:56.3050970Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:18
2025-08-01T03:51:56.3226238Z skipping: [localhost] => {
2025-08-01T03:51:56.3226783Z     "false_condition": "dir_stat.stat.exists and dir_stat.stat.isdir"
2025-08-01T03:51:56.3227320Z }
2025-08-01T03:51:56.3228032Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:51:56.3229483Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:51:56.3230676Z Read vars_file 'vars.yaml'
2025-08-01T03:51:56.3230914Z 
2025-08-01T03:51:56.3231224Z TASK [Ensure to create "/tmp/CHG123456789" directory"] *************************
2025-08-01T03:51:56.3232174Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:26
2025-08-01T03:51:56.6320604Z <127.0.0.1> ESTABLISH LOCAL CONNECTION FOR USER: runner
2025-08-01T03:51:56.6321174Z <127.0.0.1> EXEC /bin/sh -c 'echo ~runner && sleep 0'
2025-08-01T03:51:56.6323142Z <127.0.0.1> EXEC /bin/sh -c '( umask 77 && mkdir -p "` echo /home/runner/.ansible/tmp `"&& mkdir "` echo /home/runner/.ansible/tmp/ansible-tmp-1754020316.3384593-2148-64082487248353 `" && echo ansible-tmp-1754020316.3384593-2148-64082487248353="` echo /home/runner/.ansible/tmp/ansible-tmp-1754020316.3384593-2148-64082487248353 `" ) && sleep 0'
2025-08-01T03:51:56.6325110Z Including module_utils file ansible/__init__.py
2025-08-01T03:51:56.6325643Z Including module_utils file ansible/module_utils/__init__.py
2025-08-01T03:51:56.6326272Z Including module_utils file ansible/module_utils/basic.py
2025-08-01T03:51:56.6326860Z Including module_utils file ansible/module_utils/_text.py
2025-08-01T03:51:56.6327468Z Including module_utils file ansible/module_utils/common/_utils.py
2025-08-01T03:51:56.6328149Z Including module_utils file ansible/module_utils/common/__init__.py
2025-08-01T03:51:56.6328805Z Including module_utils file ansible/module_utils/common/arg_spec.py
2025-08-01T03:51:56.6329484Z Including module_utils file ansible/module_utils/common/file.py
2025-08-01T03:51:56.6330293Z Including module_utils file ansible/module_utils/common/locale.py
2025-08-01T03:51:56.6331020Z Including module_utils file ansible/module_utils/common/parameters.py
2025-08-01T03:51:56.6331773Z Including module_utils file ansible/module_utils/common/collections.py
2025-08-01T03:51:56.6332509Z Including module_utils file ansible/module_utils/common/process.py
2025-08-01T03:51:56.6333228Z Including module_utils file ansible/module_utils/common/sys_info.py
2025-08-01T03:51:56.6333976Z Including module_utils file ansible/module_utils/common/text/converters.py
2025-08-01T03:51:56.6334762Z Including module_utils file ansible/module_utils/common/text/__init__.py
2025-08-01T03:51:56.6335538Z Including module_utils file ansible/module_utils/common/text/formatters.py
2025-08-01T03:51:56.6336298Z Including module_utils file ansible/module_utils/common/validation.py
2025-08-01T03:51:56.6337032Z Including module_utils file ansible/module_utils/common/warnings.py
2025-08-01T03:51:56.6337739Z Including module_utils file ansible/module_utils/compat/selinux.py
2025-08-01T03:51:56.6338518Z Including module_utils file ansible/module_utils/compat/__init__.py
2025-08-01T03:51:56.6339218Z Including module_utils file ansible/module_utils/distro/__init__.py
2025-08-01T03:51:56.6340115Z Including module_utils file ansible/module_utils/distro/_distro.py
2025-08-01T03:51:56.6340784Z Including module_utils file ansible/module_utils/errors.py
2025-08-01T03:51:56.6341480Z Including module_utils file ansible/module_utils/parsing/convert_bool.py
2025-08-01T03:51:56.6342252Z Including module_utils file ansible/module_utils/parsing/__init__.py
2025-08-01T03:51:56.6342960Z Including module_utils file ansible/module_utils/pycompat24.py
2025-08-01T03:51:56.6343639Z Including module_utils file ansible/module_utils/six/__init__.py
2025-08-01T03:51:56.6344586Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/file.py
2025-08-01T03:51:56.6346157Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-2115ijrfxunv/tmpmy2rogj3 TO /home/runner/.ansible/tmp/ansible-tmp-1754020316.3384593-2148-64082487248353/AnsiballZ_file.py
2025-08-01T03:51:56.6348716Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754020316.3384593-2148-64082487248353/ /home/runner/.ansible/tmp/ansible-tmp-1754020316.3384593-2148-64082487248353/AnsiballZ_file.py && sleep 0'
2025-08-01T03:51:56.6352105Z <127.0.0.1> EXEC /bin/sh -c 'sudo -H -S -n  -u root /bin/sh -c '"'"'echo BECOME-SUCCESS-xnvkftrqbupevspfxwyovvvkxmjknget ; /opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754020316.3384593-2148-64082487248353/AnsiballZ_file.py'"'"' && sleep 0'
2025-08-01T03:51:56.6354276Z <127.0.0.1> EXEC /bin/sh -c 'rm -f -r /home/runner/.ansible/tmp/ansible-tmp-1754020316.3384593-2148-64082487248353/ > /dev/null 2>&1 && sleep 0'
2025-08-01T03:51:56.6355198Z changed: [localhost] => {
2025-08-01T03:51:56.6355553Z     "changed": true,
2025-08-01T03:51:56.6355872Z     "diff": {
2025-08-01T03:51:56.6356152Z         "after": {
2025-08-01T03:51:56.6356488Z             "path": "/tmp/CHG123456789",
2025-08-01T03:51:56.6356901Z             "state": "directory"
2025-08-01T03:51:56.6357259Z         },
2025-08-01T03:51:56.6357534Z         "before": {
2025-08-01T03:51:56.6357870Z             "path": "/tmp/CHG123456789",
2025-08-01T03:51:56.6358433Z             "state": "absent"
2025-08-01T03:51:56.6358776Z         }
2025-08-01T03:51:56.6359061Z     },
2025-08-01T03:51:56.6359325Z     "gid": 0,
2025-08-01T03:51:56.6359608Z     "group": "root",
2025-08-01T03:51:56.6360084Z     "invocation": {
2025-08-01T03:51:56.6360407Z         "module_args": {
2025-08-01T03:51:56.6360759Z             "_diff_peek": null,
2025-08-01T03:51:56.6361147Z             "_original_basename": null,
2025-08-01T03:51:56.6361559Z             "access_time": null,
2025-08-01T03:51:56.6361974Z             "access_time_format": "%Y%m%d%H%M.%S",
2025-08-01T03:51:56.6362411Z             "attributes": null,
2025-08-01T03:51:56.6362776Z             "follow": true,
2025-08-01T03:51:56.6363117Z             "force": false,
2025-08-01T03:51:56.6363464Z             "group": null,
2025-08-01T03:51:56.6363801Z             "mode": "0755",
2025-08-01T03:51:56.6364163Z             "modification_time": null,
2025-08-01T03:51:56.6364626Z             "modification_time_format": "%Y%m%d%H%M.%S",
2025-08-01T03:51:56.6365064Z             "owner": null,
2025-08-01T03:51:56.6365424Z             "path": "/tmp/CHG123456789",
2025-08-01T03:51:56.6365820Z             "recurse": false,
2025-08-01T03:51:56.6366207Z             "selevel": null,
2025-08-01T03:51:56.6366696Z             "serole": null,
2025-08-01T03:51:56.6367031Z             "setype": null,
2025-08-01T03:51:56.6367369Z             "seuser": null,
2025-08-01T03:51:56.6367703Z             "src": null,
2025-08-01T03:51:56.6368051Z             "state": "directory",
2025-08-01T03:51:56.6368427Z             "unsafe_writes": false
2025-08-01T03:51:56.6368784Z         }
2025-08-01T03:51:56.6369031Z     },
2025-08-01T03:51:56.6369303Z     "mode": "0755",
2025-08-01T03:51:56.6369613Z     "owner": "root",
2025-08-01T03:51:56.6370118Z     "path": "/tmp/CHG123456789",
2025-08-01T03:51:56.6370489Z     "size": 4096,
2025-08-01T03:51:56.6370808Z     "state": "directory",
2025-08-01T03:51:56.6371141Z     "uid": 0
2025-08-01T03:51:56.6371574Z }
2025-08-01T03:51:56.6372317Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:51:56.6373550Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:51:56.6374375Z Read vars_file 'vars.yaml'
2025-08-01T03:51:56.6374620Z 
2025-08-01T03:51:56.6374889Z TASK [Get the hostname] ********************************************************
2025-08-01T03:51:56.6375817Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:36
2025-08-01T03:51:56.9100269Z <127.0.0.1> ESTABLISH LOCAL CONNECTION FOR USER: runner
2025-08-01T03:51:56.9100938Z <127.0.0.1> EXEC /bin/sh -c 'echo ~runner && sleep 0'
2025-08-01T03:51:56.9102157Z <127.0.0.1> EXEC /bin/sh -c '( umask 77 && mkdir -p "` echo /home/runner/.ansible/tmp `"&& mkdir "` echo /home/runner/.ansible/tmp/ansible-tmp-1754020316.645409-2175-14083199680906 `" && echo ansible-tmp-1754020316.645409-2175-14083199680906="` echo /home/runner/.ansible/tmp/ansible-tmp-1754020316.645409-2175-14083199680906 `" ) && sleep 0'
2025-08-01T03:51:56.9103727Z Including module_utils file ansible/__init__.py
2025-08-01T03:51:56.9104084Z Including module_utils file ansible/module_utils/__init__.py
2025-08-01T03:51:56.9104449Z Including module_utils file ansible/module_utils/basic.py
2025-08-01T03:51:56.9104798Z Including module_utils file ansible/module_utils/_text.py
2025-08-01T03:51:56.9105170Z Including module_utils file ansible/module_utils/common/_utils.py
2025-08-01T03:51:56.9105597Z Including module_utils file ansible/module_utils/common/__init__.py
2025-08-01T03:51:56.9106024Z Including module_utils file ansible/module_utils/common/arg_spec.py
2025-08-01T03:51:56.9106463Z Including module_utils file ansible/module_utils/common/collections.py
2025-08-01T03:51:56.9106896Z Including module_utils file ansible/module_utils/common/file.py
2025-08-01T03:51:56.9107312Z Including module_utils file ansible/module_utils/common/locale.py
2025-08-01T03:51:56.9107742Z Including module_utils file ansible/module_utils/common/parameters.py
2025-08-01T03:51:56.9108202Z Including module_utils file ansible/module_utils/common/process.py
2025-08-01T03:51:56.9108630Z Including module_utils file ansible/module_utils/common/sys_info.py
2025-08-01T03:51:56.9109082Z Including module_utils file ansible/module_utils/common/text/converters.py
2025-08-01T03:51:56.9109548Z Including module_utils file ansible/module_utils/common/text/__init__.py
2025-08-01T03:51:56.9110828Z Including module_utils file ansible/module_utils/common/text/formatters.py
2025-08-01T03:51:56.9111304Z Including module_utils file ansible/module_utils/common/validation.py
2025-08-01T03:51:56.9111741Z Including module_utils file ansible/module_utils/common/warnings.py
2025-08-01T03:51:56.9112162Z Including module_utils file ansible/module_utils/compat/selinux.py
2025-08-01T03:51:56.9112581Z Including module_utils file ansible/module_utils/compat/__init__.py
2025-08-01T03:51:56.9113010Z Including module_utils file ansible/module_utils/distro/__init__.py
2025-08-01T03:51:56.9113428Z Including module_utils file ansible/module_utils/distro/_distro.py
2025-08-01T03:51:56.9113823Z Including module_utils file ansible/module_utils/errors.py
2025-08-01T03:51:56.9114233Z Including module_utils file ansible/module_utils/parsing/convert_bool.py
2025-08-01T03:51:56.9114684Z Including module_utils file ansible/module_utils/parsing/__init__.py
2025-08-01T03:51:56.9115097Z Including module_utils file ansible/module_utils/pycompat24.py
2025-08-01T03:51:56.9115500Z Including module_utils file ansible/module_utils/six/__init__.py
2025-08-01T03:51:56.9116082Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/command.py
2025-08-01T03:51:56.9117016Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-2115ijrfxunv/tmpk3xc2pni TO /home/runner/.ansible/tmp/ansible-tmp-1754020316.645409-2175-14083199680906/AnsiballZ_command.py
2025-08-01T03:51:56.9118284Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754020316.645409-2175-14083199680906/ /home/runner/.ansible/tmp/ansible-tmp-1754020316.645409-2175-14083199680906/AnsiballZ_command.py && sleep 0'
2025-08-01T03:51:56.9119967Z <127.0.0.1> EXEC /bin/sh -c 'sudo -H -S -n  -u root /bin/sh -c '"'"'echo BECOME-SUCCESS-kebedlokrjffobzseoqfuydhldmtewpj ; /opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754020316.645409-2175-14083199680906/AnsiballZ_command.py'"'"' && sleep 0'
2025-08-01T03:51:56.9121224Z <127.0.0.1> EXEC /bin/sh -c 'rm -f -r /home/runner/.ansible/tmp/ansible-tmp-1754020316.645409-2175-14083199680906/ > /dev/null 2>&1 && sleep 0'
2025-08-01T03:51:56.9121756Z changed: [localhost] => {
2025-08-01T03:51:56.9121952Z     "changed": true,
2025-08-01T03:51:56.9122134Z     "cmd": "hostname",
2025-08-01T03:51:56.9122321Z     "delta": "0:00:00.003153",
2025-08-01T03:51:56.9122701Z     "end": "2025-08-01 03:51:56.887898",
2025-08-01T03:51:56.9122925Z     "invocation": {
2025-08-01T03:51:56.9123097Z         "module_args": {
2025-08-01T03:51:56.9123415Z             "_raw_params": "hostname",
2025-08-01T03:51:56.9123656Z             "_uses_shell": true,
2025-08-01T03:51:56.9123879Z             "argv": null,
2025-08-01T03:51:56.9124059Z             "chdir": null,
2025-08-01T03:51:56.9124255Z             "creates": null,
2025-08-01T03:51:56.9124451Z             "executable": null,
2025-08-01T03:51:56.9124670Z             "expand_argument_vars": true,
2025-08-01T03:51:56.9124900Z             "removes": null,
2025-08-01T03:51:56.9125086Z             "stdin": null,
2025-08-01T03:51:56.9125283Z             "stdin_add_newline": true,
2025-08-01T03:51:56.9125512Z             "strip_empty_ends": true
2025-08-01T03:51:56.9125722Z         }
2025-08-01T03:51:56.9125861Z     },
2025-08-01T03:51:56.9126009Z     "msg": "",
2025-08-01T03:51:56.9126162Z     "rc": 0,
2025-08-01T03:51:56.9126336Z     "start": "2025-08-01 03:51:56.884745",
2025-08-01T03:51:56.9126548Z     "stderr": "",
2025-08-01T03:51:56.9126720Z     "stderr_lines": [],
2025-08-01T03:51:56.9126932Z     "stdout": "pkrvmjbmru5nbw0",
2025-08-01T03:51:56.9127140Z     "stdout_lines": [
2025-08-01T03:51:56.9127326Z         "pkrvmjbmru5nbw0"
2025-08-01T03:51:56.9127507Z     ]
2025-08-01T03:51:56.9127653Z }
2025-08-01T03:51:56.9128054Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:51:56.9128743Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:51:56.9129187Z Read vars_file 'vars.yaml'
2025-08-01T03:51:56.9129328Z 
2025-08-01T03:51:56.9129511Z TASK [check existence of deployment before file] *******************************
2025-08-01T03:51:56.9130197Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:43
2025-08-01T03:51:57.0911543Z <127.0.0.1> ESTABLISH LOCAL CONNECTION FOR USER: runner
2025-08-01T03:51:57.0911928Z <127.0.0.1> EXEC /bin/sh -c 'echo ~runner && sleep 0'
2025-08-01T03:51:57.0913183Z <127.0.0.1> EXEC /bin/sh -c '( umask 77 && mkdir -p "` echo /home/runner/.ansible/tmp `"&& mkdir "` echo /home/runner/.ansible/tmp/ansible-tmp-1754020316.9260292-2205-229639666628913 `" && echo ansible-tmp-1754020316.9260292-2205-229639666628913="` echo /home/runner/.ansible/tmp/ansible-tmp-1754020316.9260292-2205-229639666628913 `" ) && sleep 0'
2025-08-01T03:51:57.0914640Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/stat.py
2025-08-01T03:51:57.0915592Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-2115ijrfxunv/tmp1px19_k0 TO /home/runner/.ansible/tmp/ansible-tmp-1754020316.9260292-2205-229639666628913/AnsiballZ_stat.py
2025-08-01T03:51:57.0916895Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754020316.9260292-2205-229639666628913/ /home/runner/.ansible/tmp/ansible-tmp-1754020316.9260292-2205-229639666628913/AnsiballZ_stat.py && sleep 0'
2025-08-01T03:51:57.0918546Z <127.0.0.1> EXEC /bin/sh -c 'sudo -H -S -n  -u root /bin/sh -c '"'"'echo BECOME-SUCCESS-ktffvpxmmromgbgxmujoxoerxatgtnbx ; /opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754020316.9260292-2205-229639666628913/AnsiballZ_stat.py'"'"' && sleep 0'
2025-08-01T03:51:57.0920261Z <127.0.0.1> EXEC /bin/sh -c 'rm -f -r /home/runner/.ansible/tmp/ansible-tmp-1754020316.9260292-2205-229639666628913/ > /dev/null 2>&1 && sleep 0'
2025-08-01T03:51:57.0920855Z ok: [localhost] => {
2025-08-01T03:51:57.0921067Z     "changed": false,
2025-08-01T03:51:57.0921260Z     "invocation": {
2025-08-01T03:51:57.0921456Z         "module_args": {
2025-08-01T03:51:57.0921676Z             "checksum_algorithm": "sha1",
2025-08-01T03:51:57.0921939Z             "follow": false,
2025-08-01T03:51:57.0922164Z             "get_attributes": true,
2025-08-01T03:51:57.0922415Z             "get_checksum": true,
2025-08-01T03:51:57.0922891Z             "get_mime": true,
2025-08-01T03:51:57.0923232Z             "path": "/tmp/CHG123456789/deploy_crontab_pkrvmjbmru5nbw0_before.txt"
2025-08-01T03:51:57.0923722Z         }
2025-08-01T03:51:57.0923884Z     },
2025-08-01T03:51:57.0924051Z     "stat": {
2025-08-01T03:51:57.0924229Z         "exists": false
2025-08-01T03:51:57.0924423Z     }
2025-08-01T03:51:57.0924577Z }
2025-08-01T03:51:57.0925027Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:51:57.0925809Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:51:57.0926324Z Read vars_file 'vars.yaml'
2025-08-01T03:51:57.0926473Z 
2025-08-01T03:51:57.0926683Z TASK [check existence of deployment after file] ********************************
2025-08-01T03:51:57.0927299Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:50
2025-08-01T03:51:57.2700416Z <127.0.0.1> ESTABLISH LOCAL CONNECTION FOR USER: runner
2025-08-01T03:51:57.2700806Z <127.0.0.1> EXEC /bin/sh -c 'echo ~runner && sleep 0'
2025-08-01T03:51:57.2702057Z <127.0.0.1> EXEC /bin/sh -c '( umask 77 && mkdir -p "` echo /home/runner/.ansible/tmp `"&& mkdir "` echo /home/runner/.ansible/tmp/ansible-tmp-1754020317.1068833-2232-31815427679773 `" && echo ansible-tmp-1754020317.1068833-2232-31815427679773="` echo /home/runner/.ansible/tmp/ansible-tmp-1754020317.1068833-2232-31815427679773 `" ) && sleep 0'
2025-08-01T03:51:57.2703494Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/stat.py
2025-08-01T03:51:57.2704463Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-2115ijrfxunv/tmpc2qcok9n TO /home/runner/.ansible/tmp/ansible-tmp-1754020317.1068833-2232-31815427679773/AnsiballZ_stat.py
2025-08-01T03:51:57.2705771Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754020317.1068833-2232-31815427679773/ /home/runner/.ansible/tmp/ansible-tmp-1754020317.1068833-2232-31815427679773/AnsiballZ_stat.py && sleep 0'
2025-08-01T03:51:57.2707424Z <127.0.0.1> EXEC /bin/sh -c 'sudo -H -S -n  -u root /bin/sh -c '"'"'echo BECOME-SUCCESS-ubrpjxbcqsrirvvithbzzmhzeumgfznl ; /opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754020317.1068833-2232-31815427679773/AnsiballZ_stat.py'"'"' && sleep 0'
2025-08-01T03:51:57.2708738Z <127.0.0.1> EXEC /bin/sh -c 'rm -f -r /home/runner/.ansible/tmp/ansible-tmp-1754020317.1068833-2232-31815427679773/ > /dev/null 2>&1 && sleep 0'
2025-08-01T03:51:57.2709269Z ok: [localhost] => {
2025-08-01T03:51:57.2709463Z     "changed": false,
2025-08-01T03:51:57.2709647Z     "invocation": {
2025-08-01T03:51:57.2710010Z         "module_args": {
2025-08-01T03:51:57.2710226Z             "checksum_algorithm": "sha1",
2025-08-01T03:51:57.2710478Z             "follow": false,
2025-08-01T03:51:57.2710688Z             "get_attributes": true,
2025-08-01T03:51:57.2710931Z             "get_checksum": true,
2025-08-01T03:51:57.2711148Z             "get_mime": true,
2025-08-01T03:51:57.2711470Z             "path": "/tmp/CHG123456789/deploy_crontab_pkrvmjbmru5nbw0_after.txt"
2025-08-01T03:51:57.2711794Z         }
2025-08-01T03:51:57.2711950Z     },
2025-08-01T03:51:57.2712106Z     "stat": {
2025-08-01T03:51:57.2712273Z         "exists": false
2025-08-01T03:51:57.2712463Z     }
2025-08-01T03:51:57.2712614Z }
2025-08-01T03:51:57.2713034Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:51:57.2713756Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:51:57.2714245Z Read vars_file 'vars.yaml'
2025-08-01T03:51:57.2714383Z 
2025-08-01T03:51:57.2714571Z TASK [Run crontab -l and allow errors] *****************************************
2025-08-01T03:51:57.2715124Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:71
2025-08-01T03:51:57.4489169Z <127.0.0.1> ESTABLISH LOCAL CONNECTION FOR USER: runner
2025-08-01T03:51:57.4490176Z <127.0.0.1> EXEC /bin/sh -c 'echo ~runner && sleep 0'
2025-08-01T03:51:57.4491398Z <127.0.0.1> EXEC /bin/sh -c '( umask 77 && mkdir -p "` echo /home/runner/.ansible/tmp `"&& mkdir "` echo /home/runner/.ansible/tmp/ansible-tmp-1754020317.2805374-2259-29835690151447 `" && echo ansible-tmp-1754020317.2805374-2259-29835690151447="` echo /home/runner/.ansible/tmp/ansible-tmp-1754020317.2805374-2259-29835690151447 `" ) && sleep 0'
2025-08-01T03:51:57.4492818Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/command.py
2025-08-01T03:51:57.4493753Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-2115ijrfxunv/tmp4zw1qb8_ TO /home/runner/.ansible/tmp/ansible-tmp-1754020317.2805374-2259-29835690151447/AnsiballZ_command.py
2025-08-01T03:51:57.4495003Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754020317.2805374-2259-29835690151447/ /home/runner/.ansible/tmp/ansible-tmp-1754020317.2805374-2259-29835690151447/AnsiballZ_command.py && sleep 0'
2025-08-01T03:51:57.4496678Z <127.0.0.1> EXEC /bin/sh -c 'sudo -H -S -n  -u root /bin/sh -c '"'"'echo BECOME-SUCCESS-wisbmvkfknnlbytjzhqeovtttkfcsoho ; /opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754020317.2805374-2259-29835690151447/AnsiballZ_command.py'"'"' && sleep 0'
2025-08-01T03:51:57.4498170Z <127.0.0.1> EXEC /bin/sh -c 'rm -f -r /home/runner/.ansible/tmp/ansible-tmp-1754020317.2805374-2259-29835690151447/ > /dev/null 2>&1 && sleep 0'
2025-08-01T03:51:57.4499042Z changed: [localhost] => {
2025-08-01T03:51:57.4499379Z     "changed": true,
2025-08-01T03:51:57.4499668Z     "cmd": [
2025-08-01T03:51:57.4500081Z         "crontab",
2025-08-01T03:51:57.4500387Z         "-l"
2025-08-01T03:51:57.4500649Z     ],
2025-08-01T03:51:57.4500917Z     "delta": "0:00:00.003698",
2025-08-01T03:51:57.4501287Z     "end": "2025-08-01 03:51:57.427657",
2025-08-01T03:51:57.4501680Z     "failed_when_result": false,
2025-08-01T03:51:57.4502053Z     "invocation": {
2025-08-01T03:51:57.4502371Z         "module_args": {
2025-08-01T03:51:57.4502714Z             "_raw_params": "crontab -l",
2025-08-01T03:51:57.4503125Z             "_uses_shell": false,
2025-08-01T03:51:57.4503492Z             "argv": null,
2025-08-01T03:51:57.4503812Z             "chdir": null,
2025-08-01T03:51:57.4504148Z             "creates": null,
2025-08-01T03:51:57.4504491Z             "executable": null,
2025-08-01T03:51:57.4504871Z             "expand_argument_vars": true,
2025-08-01T03:51:57.4505257Z             "removes": null,
2025-08-01T03:51:57.4505598Z             "stdin": null,
2025-08-01T03:51:57.4505950Z             "stdin_add_newline": true,
2025-08-01T03:51:57.4506370Z             "strip_empty_ends": true
2025-08-01T03:51:57.4506726Z         }
2025-08-01T03:51:57.4506972Z     },
2025-08-01T03:51:57.4507254Z     "msg": "non-zero return code",
2025-08-01T03:51:57.4507642Z     "rc": 1,
2025-08-01T03:51:57.4507937Z     "start": "2025-08-01 03:51:57.423959",
2025-08-01T03:51:57.4508341Z     "stderr": "no crontab for root",
2025-08-01T03:51:57.4508733Z     "stderr_lines": [
2025-08-01T03:51:57.4509058Z         "no crontab for root"
2025-08-01T03:51:57.4509400Z     ],
2025-08-01T03:51:57.4509659Z     "stdout": "",
2025-08-01T03:51:57.4510141Z     "stdout_lines": []
2025-08-01T03:51:57.4510449Z }
2025-08-01T03:51:57.4511149Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:51:57.4512360Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:51:57.4513140Z Read vars_file 'vars.yaml'
2025-08-01T03:51:57.4513369Z 
2025-08-01T03:51:57.4513707Z TASK [Save crontab output to file (even if empty) for before deployment] *******
2025-08-01T03:51:57.4514674Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:79
2025-08-01T03:51:57.8947991Z <127.0.0.1> ESTABLISH LOCAL CONNECTION FOR USER: runner
2025-08-01T03:51:57.8948661Z <127.0.0.1> EXEC /bin/sh -c 'echo ~runner && sleep 0'
2025-08-01T03:51:57.8950031Z <127.0.0.1> EXEC /bin/sh -c '( umask 77 && mkdir -p "` echo /home/runner/.ansible/tmp `"&& mkdir "` echo /home/runner/.ansible/tmp/ansible-tmp-1754020317.4659984-2286-197194137293797 `" && echo ansible-tmp-1754020317.4659984-2286-197194137293797="` echo /home/runner/.ansible/tmp/ansible-tmp-1754020317.4659984-2286-197194137293797 `" ) && sleep 0'
2025-08-01T03:51:57.8951425Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/stat.py
2025-08-01T03:51:57.8952327Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-2115ijrfxunv/tmpg5iqf_rx TO /home/runner/.ansible/tmp/ansible-tmp-1754020317.4659984-2286-197194137293797/AnsiballZ_stat.py
2025-08-01T03:51:57.8953561Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754020317.4659984-2286-197194137293797/ /home/runner/.ansible/tmp/ansible-tmp-1754020317.4659984-2286-197194137293797/AnsiballZ_stat.py && sleep 0'
2025-08-01T03:51:57.8955156Z <127.0.0.1> EXEC /bin/sh -c 'sudo -H -S -n  -u root /bin/sh -c '"'"'echo BECOME-SUCCESS-fdzpdiyyhjhqvamtwpbbblzrsyivjjrs ; /opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754020317.4659984-2286-197194137293797/AnsiballZ_stat.py'"'"' && sleep 0'
2025-08-01T03:51:57.8956547Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-2115ijrfxunv/.d8rdb_zs TO /home/runner/.ansible/tmp/ansible-tmp-1754020317.4659984-2286-197194137293797/.source.txt
2025-08-01T03:51:57.8957761Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754020317.4659984-2286-197194137293797/ /home/runner/.ansible/tmp/ansible-tmp-1754020317.4659984-2286-197194137293797/.source.txt && sleep 0'
2025-08-01T03:51:57.8958573Z Including module_utils file ansible/__init__.py
2025-08-01T03:51:57.8958920Z Including module_utils file ansible/module_utils/__init__.py
2025-08-01T03:51:57.8959278Z Including module_utils file ansible/module_utils/basic.py
2025-08-01T03:51:57.8959625Z Including module_utils file ansible/module_utils/_text.py
2025-08-01T03:51:57.8960226Z Including module_utils file ansible/module_utils/common/_utils.py
2025-08-01T03:51:57.8960628Z Including module_utils file ansible/module_utils/common/__init__.py
2025-08-01T03:51:57.8961033Z Including module_utils file ansible/module_utils/common/arg_spec.py
2025-08-01T03:51:57.8961437Z Including module_utils file ansible/module_utils/common/file.py
2025-08-01T03:51:57.8961830Z Including module_utils file ansible/module_utils/common/locale.py
2025-08-01T03:51:57.8962236Z Including module_utils file ansible/module_utils/common/parameters.py
2025-08-01T03:51:57.8962660Z Including module_utils file ansible/module_utils/common/collections.py
2025-08-01T03:51:57.8963074Z Including module_utils file ansible/module_utils/common/process.py
2025-08-01T03:51:57.8963470Z Including module_utils file ansible/module_utils/common/sys_info.py
2025-08-01T03:51:57.8963904Z Including module_utils file ansible/module_utils/common/text/converters.py
2025-08-01T03:51:57.8964340Z Including module_utils file ansible/module_utils/common/text/__init__.py
2025-08-01T03:51:57.8964778Z Including module_utils file ansible/module_utils/common/text/formatters.py
2025-08-01T03:51:57.8965203Z Including module_utils file ansible/module_utils/common/validation.py
2025-08-01T03:51:57.8965604Z Including module_utils file ansible/module_utils/common/warnings.py
2025-08-01T03:51:57.8965999Z Including module_utils file ansible/module_utils/compat/selinux.py
2025-08-01T03:51:57.8966386Z Including module_utils file ansible/module_utils/compat/__init__.py
2025-08-01T03:51:57.8966771Z Including module_utils file ansible/module_utils/distro/__init__.py
2025-08-01T03:51:57.8967152Z Including module_utils file ansible/module_utils/distro/_distro.py
2025-08-01T03:51:57.8967706Z Including module_utils file ansible/module_utils/errors.py
2025-08-01T03:51:57.8968104Z Including module_utils file ansible/module_utils/parsing/convert_bool.py
2025-08-01T03:51:57.8968626Z Including module_utils file ansible/module_utils/parsing/__init__.py
2025-08-01T03:51:57.8969029Z Including module_utils file ansible/module_utils/pycompat24.py
2025-08-01T03:51:57.8969404Z Including module_utils file ansible/module_utils/six/__init__.py
2025-08-01T03:51:57.8970625Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/copy.py
2025-08-01T03:51:57.8971573Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-2115ijrfxunv/tmpoyzkyr53 TO /home/runner/.ansible/tmp/ansible-tmp-1754020317.4659984-2286-197194137293797/AnsiballZ_copy.py
2025-08-01T03:51:57.8972821Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754020317.4659984-2286-197194137293797/ /home/runner/.ansible/tmp/ansible-tmp-1754020317.4659984-2286-197194137293797/AnsiballZ_copy.py && sleep 0'
2025-08-01T03:51:57.8974394Z <127.0.0.1> EXEC /bin/sh -c 'sudo -H -S -n  -u root /bin/sh -c '"'"'echo BECOME-SUCCESS-xxubqvzcxxrkdosiiqrtfxltmcameimk ; /opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754020317.4659984-2286-197194137293797/AnsiballZ_copy.py'"'"' && sleep 0'
2025-08-01T03:51:57.8975637Z <127.0.0.1> EXEC /bin/sh -c 'rm -f -r /home/runner/.ansible/tmp/ansible-tmp-1754020317.4659984-2286-197194137293797/ > /dev/null 2>&1 && sleep 0'
2025-08-01T03:51:57.8976144Z changed: [localhost] => {
2025-08-01T03:51:57.8976347Z     "changed": true,
2025-08-01T03:51:57.8976586Z     "checksum": "3dbd06bbf60d27d2f41a22bbac038156fa5cb110",
2025-08-01T03:51:57.8976971Z     "dest": "/tmp/CHG123456789/deploy_crontab_pkrvmjbmru5nbw0_before.txt",
2025-08-01T03:51:57.8977285Z     "diff": [],
2025-08-01T03:51:57.8977537Z     "gid": 0,
2025-08-01T03:51:57.8977701Z     "group": "root",
2025-08-01T03:51:57.8977869Z     "invocation": {
2025-08-01T03:51:57.8978052Z         "module_args": {
2025-08-01T03:51:57.8978259Z             "_original_basename": ".d8rdb_zs",
2025-08-01T03:51:57.8978505Z             "attributes": null,
2025-08-01T03:51:57.8978711Z             "backup": false,
2025-08-01T03:51:57.8978971Z             "checksum": "3dbd06bbf60d27d2f41a22bbac038156fa5cb110",
2025-08-01T03:51:57.8979245Z             "content": null,
2025-08-01T03:51:57.8979544Z             "dest": "/tmp/CHG123456789/deploy_crontab_pkrvmjbmru5nbw0_before.txt",
2025-08-01T03:51:57.8980260Z             "directory_mode": null,
2025-08-01T03:51:57.8980482Z             "follow": false,
2025-08-01T03:51:57.8980680Z             "force": true,
2025-08-01T03:51:57.8980863Z             "group": null,
2025-08-01T03:51:57.8981058Z             "local_follow": null,
2025-08-01T03:51:57.8981261Z             "mode": "0644",
2025-08-01T03:51:57.8981450Z             "owner": null,
2025-08-01T03:51:57.8981633Z             "remote_src": null,
2025-08-01T03:51:57.8981835Z             "selevel": null,
2025-08-01T03:51:57.8982039Z             "serole": null,
2025-08-01T03:51:57.8982223Z             "setype": null,
2025-08-01T03:51:57.8982413Z             "seuser": null,
2025-08-01T03:51:57.8982790Z             "src": "/home/runner/.ansible/tmp/ansible-tmp-1754020317.4659984-2286-197194137293797/.source.txt",
2025-08-01T03:51:57.8983205Z             "unsafe_writes": false,
2025-08-01T03:51:57.8983419Z             "validate": null
2025-08-01T03:51:57.8983607Z         }
2025-08-01T03:51:57.8983749Z     },
2025-08-01T03:51:57.8983937Z     "md5sum": "33ed9984dc822d8dfe3f69e19613cdab",
2025-08-01T03:51:57.8984171Z     "mode": "0644",
2025-08-01T03:51:57.8984342Z     "owner": "root",
2025-08-01T03:51:57.8984511Z     "size": 28,
2025-08-01T03:51:57.8984853Z     "src": "/home/runner/.ansible/tmp/ansible-tmp-1754020317.4659984-2286-197194137293797/.source.txt",
2025-08-01T03:51:57.8985250Z     "state": "file",
2025-08-01T03:51:57.8985408Z     "uid": 0
2025-08-01T03:51:57.8985565Z }
2025-08-01T03:51:57.8986137Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:51:57.8986930Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:51:57.8987381Z Read vars_file 'vars.yaml'
2025-08-01T03:51:57.8987512Z 
2025-08-01T03:51:57.8987715Z TASK [Failure message if saving crontab failed for before deployment file] *****
2025-08-01T03:51:57.8988273Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:88
2025-08-01T03:51:57.9061741Z skipping: [localhost] => {
2025-08-01T03:51:57.9061987Z     "changed": false,
2025-08-01T03:51:57.9062229Z     "false_condition": "deploy_before_stat.stat.exists",
2025-08-01T03:51:57.9062539Z     "skip_reason": "Conditional result was False"
2025-08-01T03:51:57.9062783Z }
2025-08-01T03:51:57.9063187Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:51:57.9063876Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:51:57.9064344Z Read vars_file 'vars.yaml'
2025-08-01T03:51:57.9064487Z 
2025-08-01T03:51:57.9064631Z TASK [Creates a cron job] ******************************************************
2025-08-01T03:51:57.9065148Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:117
2025-08-01T03:51:58.2341215Z <127.0.0.1> ESTABLISH LOCAL CONNECTION FOR USER: runner
2025-08-01T03:51:58.2341632Z <127.0.0.1> EXEC /bin/sh -c 'echo ~runner && sleep 0'
2025-08-01T03:51:58.2342861Z <127.0.0.1> EXEC /bin/sh -c '( umask 77 && mkdir -p "` echo /home/runner/.ansible/tmp `"&& mkdir "` echo /home/runner/.ansible/tmp/ansible-tmp-1754020317.93058-2328-185411573486198 `" && echo ansible-tmp-1754020317.93058-2328-185411573486198="` echo /home/runner/.ansible/tmp/ansible-tmp-1754020317.93058-2328-185411573486198 `" ) && sleep 0'
2025-08-01T03:51:58.2344146Z Including module_utils file ansible/__init__.py
2025-08-01T03:51:58.2344511Z Including module_utils file ansible/module_utils/__init__.py
2025-08-01T03:51:58.2344897Z Including module_utils file ansible/module_utils/basic.py
2025-08-01T03:51:58.2345257Z Including module_utils file ansible/module_utils/_text.py
2025-08-01T03:51:58.2345636Z Including module_utils file ansible/module_utils/common/_utils.py
2025-08-01T03:51:58.2346060Z Including module_utils file ansible/module_utils/common/__init__.py
2025-08-01T03:51:58.2346486Z Including module_utils file ansible/module_utils/common/arg_spec.py
2025-08-01T03:51:58.2346899Z Including module_utils file ansible/module_utils/common/file.py
2025-08-01T03:51:58.2347314Z Including module_utils file ansible/module_utils/common/locale.py
2025-08-01T03:51:58.2347738Z Including module_utils file ansible/module_utils/common/parameters.py
2025-08-01T03:51:58.2348194Z Including module_utils file ansible/module_utils/common/collections.py
2025-08-01T03:51:58.2348627Z Including module_utils file ansible/module_utils/common/process.py
2025-08-01T03:51:58.2349047Z Including module_utils file ansible/module_utils/common/sys_info.py
2025-08-01T03:51:58.2349541Z Including module_utils file ansible/module_utils/common/text/converters.py
2025-08-01T03:51:58.2350344Z Including module_utils file ansible/module_utils/common/text/__init__.py
2025-08-01T03:51:58.2350807Z Including module_utils file ansible/module_utils/common/text/formatters.py
2025-08-01T03:51:58.2351261Z Including module_utils file ansible/module_utils/common/validation.py
2025-08-01T03:51:58.2351674Z Including module_utils file ansible/module_utils/common/warnings.py
2025-08-01T03:51:58.2352068Z Including module_utils file ansible/module_utils/compat/selinux.py
2025-08-01T03:51:58.2352452Z Including module_utils file ansible/module_utils/compat/__init__.py
2025-08-01T03:51:58.2352837Z Including module_utils file ansible/module_utils/distro/__init__.py
2025-08-01T03:51:58.2353215Z Including module_utils file ansible/module_utils/distro/_distro.py
2025-08-01T03:51:58.2353849Z Including module_utils file ansible/module_utils/errors.py
2025-08-01T03:51:58.2354378Z Including module_utils file ansible/module_utils/parsing/convert_bool.py
2025-08-01T03:51:58.2354808Z Including module_utils file ansible/module_utils/parsing/__init__.py
2025-08-01T03:51:58.2355211Z Including module_utils file ansible/module_utils/pycompat24.py
2025-08-01T03:51:58.2355591Z Including module_utils file ansible/module_utils/six/__init__.py
2025-08-01T03:51:58.2356135Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/cron.py
2025-08-01T03:51:58.2357029Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-2115ijrfxunv/tmpmyzt2v6z TO /home/runner/.ansible/tmp/ansible-tmp-1754020317.93058-2328-185411573486198/AnsiballZ_cron.py
2025-08-01T03:51:58.2358249Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754020317.93058-2328-185411573486198/ /home/runner/.ansible/tmp/ansible-tmp-1754020317.93058-2328-185411573486198/AnsiballZ_cron.py && sleep 0'
2025-08-01T03:51:58.2359937Z <127.0.0.1> EXEC /bin/sh -c 'sudo -H -S -n  -u root /bin/sh -c '"'"'echo BECOME-SUCCESS-swlvdfinkhciwpokmrasntdsawfmlupu ; /opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754020317.93058-2328-185411573486198/AnsiballZ_cron.py'"'"' && sleep 0'
2025-08-01T03:51:58.2361203Z <127.0.0.1> EXEC /bin/sh -c 'rm -f -r /home/runner/.ansible/tmp/ansible-tmp-1754020317.93058-2328-185411573486198/ > /dev/null 2>&1 && sleep 0'
2025-08-01T03:51:58.2361713Z changed: [localhost] => {
2025-08-01T03:51:58.2361919Z     "changed": true,
2025-08-01T03:51:58.2362092Z     "envs": [],
2025-08-01T03:51:58.2362264Z     "invocation": {
2025-08-01T03:51:58.2362440Z         "module_args": {
2025-08-01T03:51:58.2362640Z             "backup": false,
2025-08-01T03:51:58.2362841Z             "cron_file": null,
2025-08-01T03:51:58.2363045Z             "day": "*",
2025-08-01T03:51:58.2363230Z             "disabled": false,
2025-08-01T03:51:58.2363430Z             "env": false,
2025-08-01T03:51:58.2363618Z             "hour": "0",
2025-08-01T03:51:58.2363810Z             "insertafter": null,
2025-08-01T03:51:58.2364026Z             "insertbefore": null,
2025-08-01T03:51:58.2364264Z             "job": "/usr/bin/date >> /tmp/date_log2.txt",
2025-08-01T03:51:58.2364517Z             "minute": "*",
2025-08-01T03:51:58.2364701Z             "month": "*",
2025-08-01T03:51:58.2364912Z             "name": "Log current date every minute",
2025-08-01T03:51:58.2365163Z             "special_time": null,
2025-08-01T03:51:58.2365378Z             "state": "present",
2025-08-01T03:51:58.2365583Z             "user": "root",
2025-08-01T03:51:58.2365773Z             "weekday": "*"
2025-08-01T03:51:58.2365957Z         }
2025-08-01T03:51:58.2366098Z     },
2025-08-01T03:51:58.2366246Z     "jobs": [
2025-08-01T03:51:58.2366416Z         "Log current date every minute"
2025-08-01T03:51:58.2366635Z     ]
2025-08-01T03:51:58.2366779Z }
2025-08-01T03:51:58.2367180Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:51:58.2367864Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:51:58.2368316Z Read vars_file 'vars.yaml'
2025-08-01T03:51:58.2368454Z 
2025-08-01T03:51:58.2368638Z TASK [Post Deployment Verification] ********************************************
2025-08-01T03:51:58.2369187Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:147
2025-08-01T03:51:58.4137670Z <127.0.0.1> ESTABLISH LOCAL CONNECTION FOR USER: runner
2025-08-01T03:51:58.4138213Z <127.0.0.1> EXEC /bin/sh -c 'echo ~runner && sleep 0'
2025-08-01T03:51:58.4139425Z <127.0.0.1> EXEC /bin/sh -c '( umask 77 && mkdir -p "` echo /home/runner/.ansible/tmp `"&& mkdir "` echo /home/runner/.ansible/tmp/ansible-tmp-1754020318.2447507-2359-216771109205123 `" && echo ansible-tmp-1754020318.2447507-2359-216771109205123="` echo /home/runner/.ansible/tmp/ansible-tmp-1754020318.2447507-2359-216771109205123 `" ) && sleep 0'
2025-08-01T03:51:58.4141395Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/command.py
2025-08-01T03:51:58.4142345Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-2115ijrfxunv/tmpi8c8bcyh TO /home/runner/.ansible/tmp/ansible-tmp-1754020318.2447507-2359-216771109205123/AnsiballZ_command.py
2025-08-01T03:51:58.4143610Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754020318.2447507-2359-216771109205123/ /home/runner/.ansible/tmp/ansible-tmp-1754020318.2447507-2359-216771109205123/AnsiballZ_command.py && sleep 0'
2025-08-01T03:51:58.4145195Z <127.0.0.1> EXEC /bin/sh -c 'sudo -H -S -n  -u root /bin/sh -c '"'"'echo BECOME-SUCCESS-jfarlieymmijroggiiyyhtpejrogcvsh ; /opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754020318.2447507-2359-216771109205123/AnsiballZ_command.py'"'"' && sleep 0'
2025-08-01T03:51:58.4146483Z <127.0.0.1> EXEC /bin/sh -c 'rm -f -r /home/runner/.ansible/tmp/ansible-tmp-1754020318.2447507-2359-216771109205123/ > /dev/null 2>&1 && sleep 0'
2025-08-01T03:51:58.4147014Z changed: [localhost] => {
2025-08-01T03:51:58.4147220Z     "changed": true,
2025-08-01T03:51:58.4147394Z     "cmd": [
2025-08-01T03:51:58.4147554Z         "crontab",
2025-08-01T03:51:58.4147718Z         "-l"
2025-08-01T03:51:58.4147871Z     ],
2025-08-01T03:51:58.4148027Z     "delta": "0:00:00.002912",
2025-08-01T03:51:58.4148240Z     "end": "2025-08-01 03:51:58.391817",
2025-08-01T03:51:58.4148464Z     "invocation": {
2025-08-01T03:51:58.4148639Z         "module_args": {
2025-08-01T03:51:58.4148850Z             "_raw_params": "crontab -l",
2025-08-01T03:51:58.4149084Z             "_uses_shell": false,
2025-08-01T03:51:58.4149298Z             "argv": null,
2025-08-01T03:51:58.4149482Z             "chdir": null,
2025-08-01T03:51:58.4149686Z             "creates": null,
2025-08-01T03:51:58.4150054Z             "executable": null,
2025-08-01T03:51:58.4150281Z             "expand_argument_vars": true,
2025-08-01T03:51:58.4150514Z             "removes": null,
2025-08-01T03:51:58.4150712Z             "stdin": null,
2025-08-01T03:51:58.4150913Z             "stdin_add_newline": true,
2025-08-01T03:51:58.4151144Z             "strip_empty_ends": true
2025-08-01T03:51:58.4151356Z         }
2025-08-01T03:51:58.4151500Z     },
2025-08-01T03:51:58.4151649Z     "msg": "",
2025-08-01T03:51:58.4151804Z     "rc": 0,
2025-08-01T03:51:58.4151973Z     "start": "2025-08-01 03:51:58.388905",
2025-08-01T03:51:58.4152188Z     "stderr": "",
2025-08-01T03:51:58.4152363Z     "stderr_lines": [],
2025-08-01T03:51:58.4152760Z     "stdout": "#Ansible: Log current date every minute\n* 0 * * * /usr/bin/date >> /tmp/date_log2.txt",
2025-08-01T03:51:58.4153167Z     "stdout_lines": [
2025-08-01T03:51:58.4153385Z         "#Ansible: Log current date every minute",
2025-08-01T03:51:58.4153662Z         "* 0 * * * /usr/bin/date >> /tmp/date_log2.txt"
2025-08-01T03:51:58.4153901Z     ]
2025-08-01T03:51:58.4154045Z }
2025-08-01T03:51:58.4154460Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:51:58.4155156Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:51:58.4155610Z Read vars_file 'vars.yaml'
2025-08-01T03:51:58.4155769Z 
2025-08-01T03:51:58.4155961Z TASK [Save crontab output to file (even if empty) for after deployment] ********
2025-08-01T03:51:58.4156539Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:155
2025-08-01T03:51:58.7551691Z <127.0.0.1> ESTABLISH LOCAL CONNECTION FOR USER: runner
2025-08-01T03:51:58.7552302Z <127.0.0.1> EXEC /bin/sh -c 'echo ~runner && sleep 0'
2025-08-01T03:51:58.7554512Z <127.0.0.1> EXEC /bin/sh -c '( umask 77 && mkdir -p "` echo /home/runner/.ansible/tmp `"&& mkdir "` echo /home/runner/.ansible/tmp/ansible-tmp-1754020318.4308586-2387-250878808488120 `" && echo ansible-tmp-1754020318.4308586-2387-250878808488120="` echo /home/runner/.ansible/tmp/ansible-tmp-1754020318.4308586-2387-250878808488120 `" ) && sleep 0'
2025-08-01T03:51:58.7556980Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/stat.py
2025-08-01T03:51:58.7558499Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-2115ijrfxunv/tmphq3imd77 TO /home/runner/.ansible/tmp/ansible-tmp-1754020318.4308586-2387-250878808488120/AnsiballZ_stat.py
2025-08-01T03:51:58.7560776Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754020318.4308586-2387-250878808488120/ /home/runner/.ansible/tmp/ansible-tmp-1754020318.4308586-2387-250878808488120/AnsiballZ_stat.py && sleep 0'
2025-08-01T03:51:58.7563413Z <127.0.0.1> EXEC /bin/sh -c 'sudo -H -S -n  -u root /bin/sh -c '"'"'echo BECOME-SUCCESS-kvsjlichgvrdtebpizehfyyusbarugha ; /opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754020318.4308586-2387-250878808488120/AnsiballZ_stat.py'"'"' && sleep 0'
2025-08-01T03:51:58.7565897Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-2115ijrfxunv/.8idfvkfp TO /home/runner/.ansible/tmp/ansible-tmp-1754020318.4308586-2387-250878808488120/.source.txt
2025-08-01T03:51:58.7567969Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754020318.4308586-2387-250878808488120/ /home/runner/.ansible/tmp/ansible-tmp-1754020318.4308586-2387-250878808488120/.source.txt && sleep 0'
2025-08-01T03:51:58.7569917Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/copy.py
2025-08-01T03:51:58.7571257Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-2115ijrfxunv/tmpy7lxhfoc TO /home/runner/.ansible/tmp/ansible-tmp-1754020318.4308586-2387-250878808488120/AnsiballZ_copy.py
2025-08-01T03:51:58.7572509Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754020318.4308586-2387-250878808488120/ /home/runner/.ansible/tmp/ansible-tmp-1754020318.4308586-2387-250878808488120/AnsiballZ_copy.py && sleep 0'
2025-08-01T03:51:58.7574064Z <127.0.0.1> EXEC /bin/sh -c 'sudo -H -S -n  -u root /bin/sh -c '"'"'echo BECOME-SUCCESS-uwttygbpdtvrsxptgozpcpnidaztwnze ; /opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754020318.4308586-2387-250878808488120/AnsiballZ_copy.py'"'"' && sleep 0'
2025-08-01T03:51:58.7575297Z <127.0.0.1> EXEC /bin/sh -c 'rm -f -r /home/runner/.ansible/tmp/ansible-tmp-1754020318.4308586-2387-250878808488120/ > /dev/null 2>&1 && sleep 0'
2025-08-01T03:51:58.7575800Z changed: [localhost] => {
2025-08-01T03:51:58.7576005Z     "changed": true,
2025-08-01T03:51:58.7576238Z     "checksum": "65dd1caa04915cb7355ca0df991d5b5f4903c857",
2025-08-01T03:51:58.7576617Z     "dest": "/tmp/CHG123456789/deploy_crontab_pkrvmjbmru5nbw0_after.txt",
2025-08-01T03:51:58.7576930Z     "diff": [],
2025-08-01T03:51:58.7577094Z     "gid": 0,
2025-08-01T03:51:58.7577264Z     "group": "root",
2025-08-01T03:51:58.7577435Z     "invocation": {
2025-08-01T03:51:58.7577617Z         "module_args": {
2025-08-01T03:51:58.7577830Z             "_original_basename": ".8idfvkfp",
2025-08-01T03:51:58.7578076Z             "attributes": null,
2025-08-01T03:51:58.7578280Z             "backup": false,
2025-08-01T03:51:58.7578547Z             "checksum": "65dd1caa04915cb7355ca0df991d5b5f4903c857",
2025-08-01T03:51:58.7578833Z             "content": null,
2025-08-01T03:51:58.7579128Z             "dest": "/tmp/CHG123456789/deploy_crontab_pkrvmjbmru5nbw0_after.txt",
2025-08-01T03:51:58.7579458Z             "directory_mode": null,
2025-08-01T03:51:58.7579678Z             "follow": false,
2025-08-01T03:51:58.7580137Z             "force": true,
2025-08-01T03:51:58.7580329Z             "group": null,
2025-08-01T03:51:58.7580530Z             "local_follow": null,
2025-08-01T03:51:58.7580736Z             "mode": "0644",
2025-08-01T03:51:58.7581239Z             "owner": null,
2025-08-01T03:51:58.7581574Z             "remote_src": null,
2025-08-01T03:51:58.7581789Z             "selevel": null,
2025-08-01T03:51:58.7582131Z             "serole": null,
2025-08-01T03:51:58.7582329Z             "setype": null,
2025-08-01T03:51:58.7582520Z             "seuser": null,
2025-08-01T03:51:58.7582894Z             "src": "/home/runner/.ansible/tmp/ansible-tmp-1754020318.4308586-2387-250878808488120/.source.txt",
2025-08-01T03:51:58.7583310Z             "unsafe_writes": false,
2025-08-01T03:51:58.7583526Z             "validate": null
2025-08-01T03:51:58.7583723Z         }
2025-08-01T03:51:58.7583877Z     },
2025-08-01T03:51:58.7584063Z     "md5sum": "c771e297db3f23f637968ad749b61ede",
2025-08-01T03:51:58.7584309Z     "mode": "0644",
2025-08-01T03:51:58.7584484Z     "owner": "root",
2025-08-01T03:51:58.7584662Z     "size": 86,
2025-08-01T03:51:58.7585019Z     "src": "/home/runner/.ansible/tmp/ansible-tmp-1754020318.4308586-2387-250878808488120/.source.txt",
2025-08-01T03:51:58.7585430Z     "state": "file",
2025-08-01T03:51:58.7585594Z     "uid": 0
2025-08-01T03:51:58.7585755Z }
2025-08-01T03:51:58.7586157Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:51:58.7586845Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:51:58.7587297Z Read vars_file 'vars.yaml'
2025-08-01T03:51:58.7587433Z 
2025-08-01T03:51:58.7587630Z TASK [Failure message if saving crontab failed for after deployment file] ******
2025-08-01T03:51:58.7588202Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:164
2025-08-01T03:51:58.7651345Z skipping: [localhost] => {
2025-08-01T03:51:58.7652668Z     "changed": false,
2025-08-01T03:51:58.7653501Z     "false_condition": "deploy_after_stat.stat.exists",
2025-08-01T03:51:58.7654092Z     "skip_reason": "Conditional result was False"
2025-08-01T03:51:58.7654550Z }
2025-08-01T03:51:58.7654711Z 
2025-08-01T03:51:58.7654930Z PLAY RECAP *********************************************************************
2025-08-01T03:51:58.7655737Z localhost                  : ok=10   changed=7    unreachable=0    failed=0    skipped=3    rescued=0    ignored=0   
2025-08-01T03:51:58.7656322Z 
2025-08-01T03:51:58.8126930Z ##[group]Run ansible-playbook -vvvvv cronjob_jobs.yaml --tags deploy
2025-08-01T03:51:58.8127418Z [36;1mansible-playbook -vvvvv cronjob_jobs.yaml --tags deploy[0m
2025-08-01T03:51:58.8156929Z shell: /usr/bin/bash -e {0}
2025-08-01T03:51:58.8157147Z env:
2025-08-01T03:51:58.8157379Z   pythonLocation: /opt/hostedtoolcache/Python/3.10.18/x64
2025-08-01T03:51:58.8157743Z   LD_LIBRARY_PATH: /opt/hostedtoolcache/Python/3.10.18/x64/lib
2025-08-01T03:51:58.8158031Z ##[endgroup]
2025-08-01T03:51:59.1516407Z [WARNING]: No inventory was parsed, only implicit localhost is available
2025-08-01T03:51:59.1543122Z [WARNING]: provided hosts list is empty, only localhost is available. Note that
2025-08-01T03:51:59.1543893Z the implicit localhost does not match 'all'
2025-08-01T03:51:59.2362929Z ansible-playbook [core 2.17.13]
2025-08-01T03:51:59.2363362Z   config file = None
2025-08-01T03:51:59.2364002Z   configured module search path = ['/home/runner/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
2025-08-01T03:51:59.2364786Z   ansible python module location = /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible
2025-08-01T03:51:59.2365503Z   ansible collection location = /home/runner/.ansible/collections:/usr/share/ansible/collections
2025-08-01T03:51:59.2366119Z   executable location = /opt/hostedtoolcache/Python/3.10.18/x64/bin/ansible-playbook
2025-08-01T03:51:59.2366735Z   python version = 3.10.18 (main, Jun  4 2025, 04:04:42) [GCC 13.3.0] (/opt/hostedtoolcache/Python/3.10.18/x64/bin/python)
2025-08-01T03:51:59.2367191Z   jinja version = 3.1.6
2025-08-01T03:51:59.2367394Z   libyaml = True
2025-08-01T03:51:59.2367605Z No config file found; using defaults
2025-08-01T03:51:59.2368137Z setting up inventory plugins
2025-08-01T03:51:59.2368399Z Loading collection ansible.builtin from 
2025-08-01T03:51:59.2368855Z host_list declined parsing /etc/ansible/hosts as it did not pass its verify_file() method
2025-08-01T03:51:59.2369463Z Skipping due to inventory source not existing or not being readable by the current user
2025-08-01T03:51:59.2370304Z script declined parsing /etc/ansible/hosts as it did not pass its verify_file() method
2025-08-01T03:51:59.2370870Z auto declined parsing /etc/ansible/hosts as it did not pass its verify_file() method
2025-08-01T03:51:59.2371443Z Skipping due to inventory source not existing or not being readable by the current user
2025-08-01T03:51:59.2372014Z yaml declined parsing /etc/ansible/hosts as it did not pass its verify_file() method
2025-08-01T03:51:59.2372578Z Skipping due to inventory source not existing or not being readable by the current user
2025-08-01T03:51:59.2373139Z ini declined parsing /etc/ansible/hosts as it did not pass its verify_file() method
2025-08-01T03:51:59.2373697Z Skipping due to inventory source not existing or not being readable by the current user
2025-08-01T03:51:59.2374262Z toml declined parsing /etc/ansible/hosts as it did not pass its verify_file() method
2025-08-01T03:51:59.2375115Z Loading callback plugin default of type stdout, v2.0 from /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/plugins/callback/default.py
2025-08-01T03:51:59.2375828Z Attempting to use 'default' callback.
2025-08-01T03:51:59.2376191Z Skipping callback 'default', as we already have a stdout callback.
2025-08-01T03:51:59.2376553Z Attempting to use 'junit' callback.
2025-08-01T03:51:59.2376824Z Attempting to use 'minimal' callback.
2025-08-01T03:51:59.2377166Z Skipping callback 'minimal', as we already have a stdout callback.
2025-08-01T03:51:59.2377524Z Attempting to use 'oneline' callback.
2025-08-01T03:51:59.2377864Z Skipping callback 'oneline', as we already have a stdout callback.
2025-08-01T03:51:59.2378232Z Attempting to use 'tree' callback.
2025-08-01T03:51:59.2378398Z 
2025-08-01T03:51:59.2378590Z PLAYBOOK: cronjob_jobs.yaml ****************************************************
2025-08-01T03:51:59.2378961Z Positional arguments: cronjob_jobs.yaml
2025-08-01T03:51:59.2379221Z verbosity: 5
2025-08-01T03:51:59.2379626Z connection: ssh
2025-08-01T03:51:59.2379960Z become_method: sudo
2025-08-01T03:51:59.2380151Z tags: ('deploy',)
2025-08-01T03:51:59.2380359Z inventory: ('/etc/ansible/hosts',)
2025-08-01T03:51:59.2380564Z forks: 5
2025-08-01T03:51:59.2380728Z 1 plays in cronjob_jobs.yaml
2025-08-01T03:51:59.2381180Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:51:59.2381853Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:51:59.2382297Z Read vars_file 'vars.yaml'
2025-08-01T03:51:59.2382716Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:51:59.2383386Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:51:59.2383820Z Read vars_file 'vars.yaml'
2025-08-01T03:51:59.2384247Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:51:59.2384920Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:51:59.2385368Z Read vars_file 'vars.yaml'
2025-08-01T03:51:59.2385497Z 
2025-08-01T03:51:59.2385659Z PLAY [deployment of cronjobs] **************************************************
2025-08-01T03:51:59.2386193Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:51:59.2403856Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:51:59.2404636Z Read vars_file 'vars.yaml'
2025-08-01T03:51:59.2404794Z 
2025-08-01T03:51:59.2404974Z TASK [Check if directory exists] ***********************************************
2025-08-01T03:51:59.2405551Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:10
2025-08-01T03:51:59.5092476Z <127.0.0.1> ESTABLISH LOCAL CONNECTION FOR USER: runner
2025-08-01T03:51:59.5093115Z <127.0.0.1> EXEC /bin/sh -c 'echo ~runner && sleep 0'
2025-08-01T03:51:59.5095041Z <127.0.0.1> EXEC /bin/sh -c '( umask 77 && mkdir -p "` echo /home/runner/.ansible/tmp `"&& mkdir "` echo /home/runner/.ansible/tmp/ansible-tmp-1754020319.2577524-2433-92644613615823 `" && echo ansible-tmp-1754020319.2577524-2433-92644613615823="` echo /home/runner/.ansible/tmp/ansible-tmp-1754020319.2577524-2433-92644613615823 `" ) && sleep 0'
2025-08-01T03:51:59.5097050Z Including module_utils file ansible/__init__.py
2025-08-01T03:51:59.5097613Z Including module_utils file ansible/module_utils/__init__.py
2025-08-01T03:51:59.5098260Z Including module_utils file ansible/module_utils/basic.py
2025-08-01T03:51:59.5098864Z Including module_utils file ansible/module_utils/_text.py
2025-08-01T03:51:59.5099500Z Including module_utils file ansible/module_utils/common/_utils.py
2025-08-01T03:51:59.5100391Z Including module_utils file ansible/module_utils/common/__init__.py
2025-08-01T03:51:59.5101077Z Including module_utils file ansible/module_utils/common/arg_spec.py
2025-08-01T03:51:59.5101768Z Including module_utils file ansible/module_utils/common/file.py
2025-08-01T03:51:59.5102458Z Including module_utils file ansible/module_utils/common/locale.py
2025-08-01T03:51:59.5103188Z Including module_utils file ansible/module_utils/common/parameters.py
2025-08-01T03:51:59.5103955Z Including module_utils file ansible/module_utils/common/collections.py
2025-08-01T03:51:59.5104696Z Including module_utils file ansible/module_utils/common/process.py
2025-08-01T03:51:59.5105419Z Including module_utils file ansible/module_utils/common/sys_info.py
2025-08-01T03:51:59.5106173Z Including module_utils file ansible/module_utils/common/text/converters.py
2025-08-01T03:51:59.5106975Z Including module_utils file ansible/module_utils/common/text/__init__.py
2025-08-01T03:51:59.5108013Z Including module_utils file ansible/module_utils/common/text/formatters.py
2025-08-01T03:51:59.5108823Z Including module_utils file ansible/module_utils/common/validation.py
2025-08-01T03:51:59.5109260Z Including module_utils file ansible/module_utils/common/warnings.py
2025-08-01T03:51:59.5109666Z Including module_utils file ansible/module_utils/compat/selinux.py
2025-08-01T03:51:59.5110320Z Including module_utils file ansible/module_utils/compat/__init__.py
2025-08-01T03:51:59.5110714Z Including module_utils file ansible/module_utils/distro/__init__.py
2025-08-01T03:51:59.5111113Z Including module_utils file ansible/module_utils/distro/_distro.py
2025-08-01T03:51:59.5111482Z Including module_utils file ansible/module_utils/errors.py
2025-08-01T03:51:59.5111889Z Including module_utils file ansible/module_utils/parsing/convert_bool.py
2025-08-01T03:51:59.5112318Z Including module_utils file ansible/module_utils/parsing/__init__.py
2025-08-01T03:51:59.5112711Z Including module_utils file ansible/module_utils/pycompat24.py
2025-08-01T03:51:59.5113104Z Including module_utils file ansible/module_utils/six/__init__.py
2025-08-01T03:51:59.5113641Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/stat.py
2025-08-01T03:51:59.5114549Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-2430r0o35weg/tmphkwd3vb7 TO /home/runner/.ansible/tmp/ansible-tmp-1754020319.2577524-2433-92644613615823/AnsiballZ_stat.py
2025-08-01T03:51:59.5115789Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754020319.2577524-2433-92644613615823/ /home/runner/.ansible/tmp/ansible-tmp-1754020319.2577524-2433-92644613615823/AnsiballZ_stat.py && sleep 0'
2025-08-01T03:51:59.5117333Z <127.0.0.1> EXEC /bin/sh -c 'sudo -H -S -n  -u root /bin/sh -c '"'"'echo BECOME-SUCCESS-jvpfwkcmmjjurlikjnsvugqpnelncqrx ; /opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754020319.2577524-2433-92644613615823/AnsiballZ_stat.py'"'"' && sleep 0'
2025-08-01T03:51:59.5118750Z <127.0.0.1> EXEC /bin/sh -c 'rm -f -r /home/runner/.ansible/tmp/ansible-tmp-1754020319.2577524-2433-92644613615823/ > /dev/null 2>&1 && sleep 0'
2025-08-01T03:51:59.5119325Z ok: [localhost] => {
2025-08-01T03:51:59.5119642Z     "changed": false,
2025-08-01T03:51:59.5120293Z     "invocation": {
2025-08-01T03:51:59.5120481Z         "module_args": {
2025-08-01T03:51:59.5120700Z             "checksum_algorithm": "sha1",
2025-08-01T03:51:59.5120969Z             "follow": false,
2025-08-01T03:51:59.5121183Z             "get_attributes": true,
2025-08-01T03:51:59.5121408Z             "get_checksum": true,
2025-08-01T03:51:59.5121634Z             "get_mime": true,
2025-08-01T03:51:59.5121853Z             "path": "/tmp/CHG123456789"
2025-08-01T03:51:59.5122074Z         }
2025-08-01T03:51:59.5122224Z     },
2025-08-01T03:51:59.5122367Z     "stat": {
2025-08-01T03:51:59.5122539Z         "atime": 1754020316.6043227,
2025-08-01T03:51:59.5122753Z         "attr_flags": "e",
2025-08-01T03:51:59.5122954Z         "attributes": [
2025-08-01T03:51:59.5123136Z             "extents"
2025-08-01T03:51:59.5123308Z         ],
2025-08-01T03:51:59.5123463Z         "block_size": 4096,
2025-08-01T03:51:59.5123654Z         "blocks": 8,
2025-08-01T03:51:59.5123841Z         "charset": "binary",
2025-08-01T03:51:59.5124037Z         "ctime": 1754020318.733304,
2025-08-01T03:51:59.5124240Z         "dev": 2049,
2025-08-01T03:51:59.5124411Z         "device_type": 0,
2025-08-01T03:51:59.5124609Z         "executable": true,
2025-08-01T03:51:59.5124795Z         "exists": true,
2025-08-01T03:51:59.5124976Z         "gid": 0,
2025-08-01T03:51:59.5125140Z         "gr_name": "root",
2025-08-01T03:51:59.5125332Z         "inode": 801305,
2025-08-01T03:51:59.5125516Z         "isblk": false,
2025-08-01T03:51:59.5125693Z         "ischr": false,
2025-08-01T03:51:59.5125868Z         "isdir": true,
2025-08-01T03:51:59.5126043Z         "isfifo": false,
2025-08-01T03:51:59.5126225Z         "isgid": false,
2025-08-01T03:51:59.5126392Z         "islnk": false,
2025-08-01T03:51:59.5126712Z         "isreg": false,
2025-08-01T03:51:59.5126895Z         "issock": false,
2025-08-01T03:51:59.5127077Z         "isuid": false,
2025-08-01T03:51:59.5127269Z         "mimetype": "inode/directory",
2025-08-01T03:51:59.5127495Z         "mode": "0755",
2025-08-01T03:51:59.5127671Z         "mtime": 1754020318.733304,
2025-08-01T03:51:59.5127876Z         "nlink": 2,
2025-08-01T03:51:59.5128060Z         "path": "/tmp/CHG123456789",
2025-08-01T03:51:59.5128278Z         "pw_name": "root",
2025-08-01T03:51:59.5128485Z         "readable": true,
2025-08-01T03:51:59.5128669Z         "rgrp": true,
2025-08-01T03:51:59.5128850Z         "roth": true,
2025-08-01T03:51:59.5129012Z         "rusr": true,
2025-08-01T03:51:59.5129187Z         "size": 4096,
2025-08-01T03:51:59.5129352Z         "uid": 0,
2025-08-01T03:51:59.5129529Z         "version": "1835074869",
2025-08-01T03:51:59.5129889Z         "wgrp": false,
2025-08-01T03:51:59.5130217Z         "woth": false,
2025-08-01T03:51:59.5130421Z         "writeable": true,
2025-08-01T03:51:59.5130617Z         "wusr": true,
2025-08-01T03:51:59.5130796Z         "xgrp": true,
2025-08-01T03:51:59.5130961Z         "xoth": true,
2025-08-01T03:51:59.5131135Z         "xusr": true
2025-08-01T03:51:59.5131299Z     }
2025-08-01T03:51:59.5131449Z }
2025-08-01T03:51:59.5131856Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:51:59.5132554Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:51:59.5132998Z Read vars_file 'vars.yaml'
2025-08-01T03:51:59.5133138Z 
2025-08-01T03:51:59.5133312Z TASK [Show result if directory exists] *****************************************
2025-08-01T03:51:59.5134031Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:18
2025-08-01T03:51:59.5397085Z ok: [localhost] => {
2025-08-01T03:51:59.5397509Z     "msg": "Directory exists at /tmp/CHG123456789"
2025-08-01T03:51:59.5397935Z }
2025-08-01T03:51:59.5398664Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:51:59.5400108Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:51:59.5400912Z Read vars_file 'vars.yaml'
2025-08-01T03:51:59.5401155Z 
2025-08-01T03:51:59.5401463Z TASK [Ensure to create "/tmp/CHG123456789" directory"] *************************
2025-08-01T03:51:59.5402420Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:26
2025-08-01T03:51:59.5510279Z skipping: [localhost] => {
2025-08-01T03:51:59.5510738Z     "changed": false,
2025-08-01T03:51:59.5511120Z     "false_condition": "not dir_stat.stat.exists",
2025-08-01T03:51:59.5511630Z     "skip_reason": "Conditional result was False"
2025-08-01T03:51:59.5512047Z }
2025-08-01T03:51:59.5512758Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:51:59.5513961Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:51:59.5514766Z Read vars_file 'vars.yaml'
2025-08-01T03:51:59.5514994Z 
2025-08-01T03:51:59.5515240Z TASK [Get the hostname] ********************************************************
2025-08-01T03:51:59.5516132Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:36
2025-08-01T03:51:59.8272481Z <127.0.0.1> ESTABLISH LOCAL CONNECTION FOR USER: runner
2025-08-01T03:51:59.8272956Z <127.0.0.1> EXEC /bin/sh -c 'echo ~runner && sleep 0'
2025-08-01T03:51:59.8274435Z <127.0.0.1> EXEC /bin/sh -c '( umask 77 && mkdir -p "` echo /home/runner/.ansible/tmp `"&& mkdir "` echo /home/runner/.ansible/tmp/ansible-tmp-1754020319.5631256-2464-27143331334140 `" && echo ansible-tmp-1754020319.5631256-2464-27143331334140="` echo /home/runner/.ansible/tmp/ansible-tmp-1754020319.5631256-2464-27143331334140 `" ) && sleep 0'
2025-08-01T03:51:59.8275678Z Including module_utils file ansible/__init__.py
2025-08-01T03:51:59.8276046Z Including module_utils file ansible/module_utils/__init__.py
2025-08-01T03:51:59.8276450Z Including module_utils file ansible/module_utils/basic.py
2025-08-01T03:51:59.8276840Z Including module_utils file ansible/module_utils/_text.py
2025-08-01T03:51:59.8277256Z Including module_utils file ansible/module_utils/common/_utils.py
2025-08-01T03:51:59.8277707Z Including module_utils file ansible/module_utils/common/__init__.py
2025-08-01T03:51:59.8278168Z Including module_utils file ansible/module_utils/common/arg_spec.py
2025-08-01T03:51:59.8278632Z Including module_utils file ansible/module_utils/common/collections.py
2025-08-01T03:51:59.8279098Z Including module_utils file ansible/module_utils/common/file.py
2025-08-01T03:51:59.8279528Z Including module_utils file ansible/module_utils/common/locale.py
2025-08-01T03:51:59.8280340Z Including module_utils file ansible/module_utils/common/parameters.py
2025-08-01T03:51:59.8280936Z Including module_utils file ansible/module_utils/common/process.py
2025-08-01T03:51:59.8281381Z Including module_utils file ansible/module_utils/common/sys_info.py
2025-08-01T03:51:59.8281869Z Including module_utils file ansible/module_utils/common/text/converters.py
2025-08-01T03:51:59.8282336Z Including module_utils file ansible/module_utils/common/text/__init__.py
2025-08-01T03:51:59.8282800Z Including module_utils file ansible/module_utils/common/text/formatters.py
2025-08-01T03:51:59.8283249Z Including module_utils file ansible/module_utils/common/validation.py
2025-08-01T03:51:59.8283680Z Including module_utils file ansible/module_utils/common/warnings.py
2025-08-01T03:51:59.8284280Z Including module_utils file ansible/module_utils/compat/selinux.py
2025-08-01T03:51:59.8284697Z Including module_utils file ansible/module_utils/compat/__init__.py
2025-08-01T03:51:59.8285114Z Including module_utils file ansible/module_utils/distro/__init__.py
2025-08-01T03:51:59.8285528Z Including module_utils file ansible/module_utils/distro/_distro.py
2025-08-01T03:51:59.8285927Z Including module_utils file ansible/module_utils/errors.py
2025-08-01T03:51:59.8286344Z Including module_utils file ansible/module_utils/parsing/convert_bool.py
2025-08-01T03:51:59.8286788Z Including module_utils file ansible/module_utils/parsing/__init__.py
2025-08-01T03:51:59.8287209Z Including module_utils file ansible/module_utils/pycompat24.py
2025-08-01T03:51:59.8287610Z Including module_utils file ansible/module_utils/six/__init__.py
2025-08-01T03:51:59.8288191Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/command.py
2025-08-01T03:51:59.8289168Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-2430r0o35weg/tmpimdqgs8f TO /home/runner/.ansible/tmp/ansible-tmp-1754020319.5631256-2464-27143331334140/AnsiballZ_command.py
2025-08-01T03:51:59.8290697Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754020319.5631256-2464-27143331334140/ /home/runner/.ansible/tmp/ansible-tmp-1754020319.5631256-2464-27143331334140/AnsiballZ_command.py && sleep 0'
2025-08-01T03:51:59.8292282Z <127.0.0.1> EXEC /bin/sh -c 'sudo -H -S -n  -u root /bin/sh -c '"'"'echo BECOME-SUCCESS-ofzfuzuqspnswcidettmwptklhmyyvtr ; /opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754020319.5631256-2464-27143331334140/AnsiballZ_command.py'"'"' && sleep 0'
2025-08-01T03:51:59.8293541Z <127.0.0.1> EXEC /bin/sh -c 'rm -f -r /home/runner/.ansible/tmp/ansible-tmp-1754020319.5631256-2464-27143331334140/ > /dev/null 2>&1 && sleep 0'
2025-08-01T03:51:59.8294051Z changed: [localhost] => {
2025-08-01T03:51:59.8294257Z     "changed": true,
2025-08-01T03:51:59.8294435Z     "cmd": "hostname",
2025-08-01T03:51:59.8294623Z     "delta": "0:00:00.003088",
2025-08-01T03:51:59.8294828Z     "end": "2025-08-01 03:51:59.805354",
2025-08-01T03:51:59.8295056Z     "invocation": {
2025-08-01T03:51:59.8295233Z         "module_args": {
2025-08-01T03:51:59.8295563Z             "_raw_params": "hostname",
2025-08-01T03:51:59.8295806Z             "_uses_shell": true,
2025-08-01T03:51:59.8296010Z             "argv": null,
2025-08-01T03:51:59.8296202Z             "chdir": null,
2025-08-01T03:51:59.8296388Z             "creates": null,
2025-08-01T03:51:59.8296592Z             "executable": null,
2025-08-01T03:51:59.8296803Z             "expand_argument_vars": true,
2025-08-01T03:51:59.8297034Z             "removes": null,
2025-08-01T03:51:59.8297238Z             "stdin": null,
2025-08-01T03:51:59.8297437Z             "stdin_add_newline": true,
2025-08-01T03:51:59.8297661Z             "strip_empty_ends": true
2025-08-01T03:51:59.8297873Z         }
2025-08-01T03:51:59.8298013Z     },
2025-08-01T03:51:59.8298152Z     "msg": "",
2025-08-01T03:51:59.8298330Z     "rc": 0,
2025-08-01T03:51:59.8298496Z     "start": "2025-08-01 03:51:59.802266",
2025-08-01T03:51:59.8298710Z     "stderr": "",
2025-08-01T03:51:59.8298876Z     "stderr_lines": [],
2025-08-01T03:51:59.8299079Z     "stdout": "pkrvmjbmru5nbw0",
2025-08-01T03:51:59.8299288Z     "stdout_lines": [
2025-08-01T03:51:59.8299475Z         "pkrvmjbmru5nbw0"
2025-08-01T03:51:59.8299653Z     ]
2025-08-01T03:51:59.8300008Z }
2025-08-01T03:51:59.8300423Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:51:59.8301099Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:51:59.8301549Z Read vars_file 'vars.yaml'
2025-08-01T03:51:59.8301679Z 
2025-08-01T03:51:59.8301862Z TASK [check existence of deployment before file] *******************************
2025-08-01T03:51:59.8302543Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:43
2025-08-01T03:52:00.3404998Z <127.0.0.1> ESTABLISH LOCAL CONNECTION FOR USER: runner
2025-08-01T03:52:00.3405619Z <127.0.0.1> EXEC /bin/sh -c 'echo ~runner && sleep 0'
2025-08-01T03:52:00.3407335Z <127.0.0.1> EXEC /bin/sh -c '( umask 77 && mkdir -p "` echo /home/runner/.ansible/tmp `"&& mkdir "` echo /home/runner/.ansible/tmp/ansible-tmp-1754020319.8431034-2493-8732660471647 `" && echo ansible-tmp-1754020319.8431034-2493-8732660471647="` echo /home/runner/.ansible/tmp/ansible-tmp-1754020319.8431034-2493-8732660471647 `" ) && sleep 0'
2025-08-01T03:52:00.3409544Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/stat.py
2025-08-01T03:52:00.3410631Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-2430r0o35weg/tmp5tdrdsx2 TO /home/runner/.ansible/tmp/ansible-tmp-1754020319.8431034-2493-8732660471647/AnsiballZ_stat.py
2025-08-01T03:52:00.3411884Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754020319.8431034-2493-8732660471647/ /home/runner/.ansible/tmp/ansible-tmp-1754020319.8431034-2493-8732660471647/AnsiballZ_stat.py && sleep 0'
2025-08-01T03:52:00.3413402Z <127.0.0.1> EXEC /bin/sh -c 'sudo -H -S -n  -u root /bin/sh -c '"'"'echo BECOME-SUCCESS-uzfttexemzwesxxewogffiuryuctabcr ; /opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754020319.8431034-2493-8732660471647/AnsiballZ_stat.py'"'"' && sleep 0'
2025-08-01T03:52:00.3415501Z <127.0.0.1> EXEC /bin/sh -c 'rm -f -r /home/runner/.ansible/tmp/ansible-tmp-1754020319.8431034-2493-8732660471647/ > /dev/null 2>&1 && sleep 0'
2025-08-01T03:52:00.3416345Z ok: [localhost] => {
2025-08-01T03:52:00.3416662Z     "changed": false,
2025-08-01T03:52:00.3416975Z     "invocation": {
2025-08-01T03:52:00.3417284Z         "module_args": {
2025-08-01T03:52:00.3417638Z             "checksum_algorithm": "sha1",
2025-08-01T03:52:00.3418065Z             "follow": false,
2025-08-01T03:52:00.3418432Z             "get_attributes": true,
2025-08-01T03:52:00.3418787Z             "get_checksum": true,
2025-08-01T03:52:00.3419150Z             "get_mime": true,
2025-08-01T03:52:00.3419644Z             "path": "/tmp/CHG123456789/deploy_crontab_pkrvmjbmru5nbw0_before.txt"
2025-08-01T03:52:00.3420635Z         }
2025-08-01T03:52:00.3420902Z     },
2025-08-01T03:52:00.3421155Z     "stat": {
2025-08-01T03:52:00.3421468Z         "atime": 1754020317.8732972,
2025-08-01T03:52:00.3421834Z         "attr_flags": "e",
2025-08-01T03:52:00.3422167Z         "attributes": [
2025-08-01T03:52:00.3422455Z             "extents"
2025-08-01T03:52:00.3422726Z         ],
2025-08-01T03:52:00.3422981Z         "block_size": 4096,
2025-08-01T03:52:00.3423287Z         "blocks": 8,
2025-08-01T03:52:00.3423558Z         "charset": "us-ascii",
2025-08-01T03:52:00.3423817Z         "checksum": "3dbd06bbf60d27d2f41a22bbac038156fa5cb110",
2025-08-01T03:52:00.3424099Z         "ctime": 1754020317.8732972,
2025-08-01T03:52:00.3424310Z         "dev": 2049,
2025-08-01T03:52:00.3424486Z         "device_type": 0,
2025-08-01T03:52:00.3424674Z         "executable": false,
2025-08-01T03:52:00.3424870Z         "exists": true,
2025-08-01T03:52:00.3425036Z         "gid": 0,
2025-08-01T03:52:00.3425207Z         "gr_name": "root",
2025-08-01T03:52:00.3425401Z         "inode": 801304,
2025-08-01T03:52:00.3425575Z         "isblk": false,
2025-08-01T03:52:00.3425747Z         "ischr": false,
2025-08-01T03:52:00.3425910Z         "isdir": false,
2025-08-01T03:52:00.3426080Z         "isfifo": false,
2025-08-01T03:52:00.3426251Z         "isgid": false,
2025-08-01T03:52:00.3426422Z         "islnk": false,
2025-08-01T03:52:00.3426583Z         "isreg": true,
2025-08-01T03:52:00.3426757Z         "issock": false,
2025-08-01T03:52:00.3426926Z         "isuid": false,
2025-08-01T03:52:00.3427111Z         "mimetype": "text/plain",
2025-08-01T03:52:00.3427320Z         "mode": "0644",
2025-08-01T03:52:00.3427493Z         "mtime": 1754020317.624295,
2025-08-01T03:52:00.3427883Z         "nlink": 1,
2025-08-01T03:52:00.3428152Z         "path": "/tmp/CHG123456789/deploy_crontab_pkrvmjbmru5nbw0_before.txt",
2025-08-01T03:52:00.3428477Z         "pw_name": "root",
2025-08-01T03:52:00.3428675Z         "readable": true,
2025-08-01T03:52:00.3428859Z         "rgrp": true,
2025-08-01T03:52:00.3429025Z         "roth": true,
2025-08-01T03:52:00.3429191Z         "rusr": true,
2025-08-01T03:52:00.3429348Z         "size": 28,
2025-08-01T03:52:00.3429508Z         "uid": 0,
2025-08-01T03:52:00.3429680Z         "version": "3420678756",
2025-08-01T03:52:00.3430199Z         "wgrp": false,
2025-08-01T03:52:00.3430374Z         "woth": false,
2025-08-01T03:52:00.3430543Z         "writeable": true,
2025-08-01T03:52:00.3430723Z         "wusr": true,
2025-08-01T03:52:00.3430884Z         "xgrp": false,
2025-08-01T03:52:00.3431049Z         "xoth": false,
2025-08-01T03:52:00.3431209Z         "xusr": false
2025-08-01T03:52:00.3431370Z     }
2025-08-01T03:52:00.3431511Z }
2025-08-01T03:52:00.3431913Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:52:00.3432600Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:52:00.3433044Z Read vars_file 'vars.yaml'
2025-08-01T03:52:00.3433171Z 
2025-08-01T03:52:00.3433359Z TASK [check existence of deployment after file] ********************************
2025-08-01T03:52:00.3433910Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:50
2025-08-01T03:52:00.5308680Z <127.0.0.1> ESTABLISH LOCAL CONNECTION FOR USER: runner
2025-08-01T03:52:00.5309274Z <127.0.0.1> EXEC /bin/sh -c 'echo ~runner && sleep 0'
2025-08-01T03:52:00.5311639Z <127.0.0.1> EXEC /bin/sh -c '( umask 77 && mkdir -p "` echo /home/runner/.ansible/tmp `"&& mkdir "` echo /home/runner/.ansible/tmp/ansible-tmp-1754020320.3565679-2524-268842663156295 `" && echo ansible-tmp-1754020320.3565679-2524-268842663156295="` echo /home/runner/.ansible/tmp/ansible-tmp-1754020320.3565679-2524-268842663156295 `" ) && sleep 0'
2025-08-01T03:52:00.5313951Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/stat.py
2025-08-01T03:52:00.5315737Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-2430r0o35weg/tmpnev8mfmv TO /home/runner/.ansible/tmp/ansible-tmp-1754020320.3565679-2524-268842663156295/AnsiballZ_stat.py
2025-08-01T03:52:00.5317880Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754020320.3565679-2524-268842663156295/ /home/runner/.ansible/tmp/ansible-tmp-1754020320.3565679-2524-268842663156295/AnsiballZ_stat.py && sleep 0'
2025-08-01T03:52:00.5320767Z <127.0.0.1> EXEC /bin/sh -c 'sudo -H -S -n  -u root /bin/sh -c '"'"'echo BECOME-SUCCESS-ycgjlafwwhtqbhmtjiehhfhjhbzxaaiz ; /opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754020320.3565679-2524-268842663156295/AnsiballZ_stat.py'"'"' && sleep 0'
2025-08-01T03:52:00.5322986Z <127.0.0.1> EXEC /bin/sh -c 'rm -f -r /home/runner/.ansible/tmp/ansible-tmp-1754020320.3565679-2524-268842663156295/ > /dev/null 2>&1 && sleep 0'
2025-08-01T03:52:00.5323880Z ok: [localhost] => {
2025-08-01T03:52:00.5324215Z     "changed": false,
2025-08-01T03:52:00.5324541Z     "invocation": {
2025-08-01T03:52:00.5324851Z         "module_args": {
2025-08-01T03:52:00.5325207Z             "checksum_algorithm": "sha1",
2025-08-01T03:52:00.5325629Z             "follow": false,
2025-08-01T03:52:00.5325876Z             "get_attributes": true,
2025-08-01T03:52:00.5326111Z             "get_checksum": true,
2025-08-01T03:52:00.5326325Z             "get_mime": true,
2025-08-01T03:52:00.5326631Z             "path": "/tmp/CHG123456789/deploy_crontab_pkrvmjbmru5nbw0_after.txt"
2025-08-01T03:52:00.5326944Z         }
2025-08-01T03:52:00.5327092Z     },
2025-08-01T03:52:00.5327240Z     "stat": {
2025-08-01T03:52:00.5327407Z         "atime": 1754020318.733304,
2025-08-01T03:52:00.5327819Z         "attr_flags": "e",
2025-08-01T03:52:00.5328010Z         "attributes": [
2025-08-01T03:52:00.5328196Z             "extents"
2025-08-01T03:52:00.5328359Z         ],
2025-08-01T03:52:00.5328520Z         "block_size": 4096,
2025-08-01T03:52:00.5328704Z         "blocks": 8,
2025-08-01T03:52:00.5328900Z         "charset": "us-ascii",
2025-08-01T03:52:00.5329166Z         "checksum": "65dd1caa04915cb7355ca0df991d5b5f4903c857",
2025-08-01T03:52:00.5329447Z         "ctime": 1754020318.733304,
2025-08-01T03:52:00.5329681Z         "dev": 2049,
2025-08-01T03:52:00.5330078Z         "device_type": 0,
2025-08-01T03:52:00.5330277Z         "executable": false,
2025-08-01T03:52:00.5330470Z         "exists": true,
2025-08-01T03:52:00.5330645Z         "gid": 0,
2025-08-01T03:52:00.5330814Z         "gr_name": "root",
2025-08-01T03:52:00.5330998Z         "inode": 801334,
2025-08-01T03:52:00.5331181Z         "isblk": false,
2025-08-01T03:52:00.5331351Z         "ischr": false,
2025-08-01T03:52:00.5331537Z         "isdir": false,
2025-08-01T03:52:00.5331710Z         "isfifo": false,
2025-08-01T03:52:00.5331894Z         "isgid": false,
2025-08-01T03:52:00.5332062Z         "islnk": false,
2025-08-01T03:52:00.5332237Z         "isreg": true,
2025-08-01T03:52:00.5332409Z         "issock": false,
2025-08-01T03:52:00.5332631Z         "isuid": false,
2025-08-01T03:52:00.5332816Z         "mimetype": "text/plain",
2025-08-01T03:52:00.5333030Z         "mode": "0644",
2025-08-01T03:52:00.5333215Z         "mtime": 1754020318.5883029,
2025-08-01T03:52:00.5333422Z         "nlink": 1,
2025-08-01T03:52:00.5333696Z         "path": "/tmp/CHG123456789/deploy_crontab_pkrvmjbmru5nbw0_after.txt",
2025-08-01T03:52:00.5334017Z         "pw_name": "root",
2025-08-01T03:52:00.5334214Z         "readable": true,
2025-08-01T03:52:00.5334399Z         "rgrp": true,
2025-08-01T03:52:00.5334579Z         "roth": true,
2025-08-01T03:52:00.5334743Z         "rusr": true,
2025-08-01T03:52:00.5334910Z         "size": 86,
2025-08-01T03:52:00.5335076Z         "uid": 0,
2025-08-01T03:52:00.5335246Z         "version": "3292935549",
2025-08-01T03:52:00.5335456Z         "wgrp": false,
2025-08-01T03:52:00.5335632Z         "woth": false,
2025-08-01T03:52:00.5335813Z         "writeable": true,
2025-08-01T03:52:00.5335996Z         "wusr": true,
2025-08-01T03:52:00.5336451Z         "xgrp": false,
2025-08-01T03:52:00.5336707Z         "xoth": false,
2025-08-01T03:52:00.5336892Z         "xusr": false
2025-08-01T03:52:00.5337059Z     }
2025-08-01T03:52:00.5337209Z }
2025-08-01T03:52:00.5337614Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:52:00.5338324Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:52:00.5338781Z Read vars_file 'vars.yaml'
2025-08-01T03:52:00.5338910Z 
2025-08-01T03:52:00.5339083Z TASK [Run crontab -l and allow errors] *****************************************
2025-08-01T03:52:00.5339640Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:71
2025-08-01T03:52:00.7127788Z <127.0.0.1> ESTABLISH LOCAL CONNECTION FOR USER: runner
2025-08-01T03:52:00.7128417Z <127.0.0.1> EXEC /bin/sh -c 'echo ~runner && sleep 0'
2025-08-01T03:52:00.7130700Z <127.0.0.1> EXEC /bin/sh -c '( umask 77 && mkdir -p "` echo /home/runner/.ansible/tmp `"&& mkdir "` echo /home/runner/.ansible/tmp/ansible-tmp-1754020320.5412848-2553-267505248205793 `" && echo ansible-tmp-1754020320.5412848-2553-267505248205793="` echo /home/runner/.ansible/tmp/ansible-tmp-1754020320.5412848-2553-267505248205793 `" ) && sleep 0'
2025-08-01T03:52:00.7133027Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/command.py
2025-08-01T03:52:00.7134612Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-2430r0o35weg/tmp1yuh4b8m TO /home/runner/.ansible/tmp/ansible-tmp-1754020320.5412848-2553-267505248205793/AnsiballZ_command.py
2025-08-01T03:52:00.7137067Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754020320.5412848-2553-267505248205793/ /home/runner/.ansible/tmp/ansible-tmp-1754020320.5412848-2553-267505248205793/AnsiballZ_command.py && sleep 0'
2025-08-01T03:52:00.7139959Z <127.0.0.1> EXEC /bin/sh -c 'sudo -H -S -n  -u root /bin/sh -c '"'"'echo BECOME-SUCCESS-ttolzozpvkuyqsllridpdpvgzeosyrzj ; /opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754020320.5412848-2553-267505248205793/AnsiballZ_command.py'"'"' && sleep 0'
2025-08-01T03:52:00.7142189Z <127.0.0.1> EXEC /bin/sh -c 'rm -f -r /home/runner/.ansible/tmp/ansible-tmp-1754020320.5412848-2553-267505248205793/ > /dev/null 2>&1 && sleep 0'
2025-08-01T03:52:00.7143097Z changed: [localhost] => {
2025-08-01T03:52:00.7143450Z     "changed": true,
2025-08-01T03:52:00.7143758Z     "cmd": [
2025-08-01T03:52:00.7143975Z         "crontab",
2025-08-01T03:52:00.7144144Z         "-l"
2025-08-01T03:52:00.7144300Z     ],
2025-08-01T03:52:00.7144464Z     "delta": "0:00:00.003053",
2025-08-01T03:52:00.7144680Z     "end": "2025-08-01 03:52:00.690596",
2025-08-01T03:52:00.7144920Z     "failed_when_result": false,
2025-08-01T03:52:00.7145135Z     "invocation": {
2025-08-01T03:52:00.7145340Z         "module_args": {
2025-08-01T03:52:00.7145554Z             "_raw_params": "crontab -l",
2025-08-01T03:52:00.7145788Z             "_uses_shell": false,
2025-08-01T03:52:00.7146002Z             "argv": null,
2025-08-01T03:52:00.7146187Z             "chdir": null,
2025-08-01T03:52:00.7146381Z             "creates": null,
2025-08-01T03:52:00.7146588Z             "executable": null,
2025-08-01T03:52:00.7146807Z             "expand_argument_vars": true,
2025-08-01T03:52:00.7147041Z             "removes": null,
2025-08-01T03:52:00.7147229Z             "stdin": null,
2025-08-01T03:52:00.7147436Z             "stdin_add_newline": true,
2025-08-01T03:52:00.7147664Z             "strip_empty_ends": true
2025-08-01T03:52:00.7147875Z         }
2025-08-01T03:52:00.7148019Z     },
2025-08-01T03:52:00.7148163Z     "msg": "",
2025-08-01T03:52:00.7148313Z     "rc": 0,
2025-08-01T03:52:00.7148480Z     "start": "2025-08-01 03:52:00.687543",
2025-08-01T03:52:00.7148697Z     "stderr": "",
2025-08-01T03:52:00.7148862Z     "stderr_lines": [],
2025-08-01T03:52:00.7149378Z     "stdout": "#Ansible: Log current date every minute\n* 0 * * * /usr/bin/date >> /tmp/date_log2.txt",
2025-08-01T03:52:00.7149967Z     "stdout_lines": [
2025-08-01T03:52:00.7150206Z         "#Ansible: Log current date every minute",
2025-08-01T03:52:00.7150489Z         "* 0 * * * /usr/bin/date >> /tmp/date_log2.txt"
2025-08-01T03:52:00.7150726Z     ]
2025-08-01T03:52:00.7150866Z }
2025-08-01T03:52:00.7151274Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:52:00.7151966Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:52:00.7152414Z Read vars_file 'vars.yaml'
2025-08-01T03:52:00.7152558Z 
2025-08-01T03:52:00.7152761Z TASK [Save crontab output to file (even if empty) for before deployment] *******
2025-08-01T03:52:00.7153309Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:79
2025-08-01T03:52:00.7232376Z skipping: [localhost] => {
2025-08-01T03:52:00.7232791Z     "changed": false,
2025-08-01T03:52:00.7233227Z     "false_condition": "not deploy_before_stat.stat.exists",
2025-08-01T03:52:00.7233787Z     "skip_reason": "Conditional result was False"
2025-08-01T03:52:00.7234204Z }
2025-08-01T03:52:00.7234907Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:52:00.7236108Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:52:00.7236955Z Read vars_file 'vars.yaml'
2025-08-01T03:52:00.7237186Z 
2025-08-01T03:52:00.7237527Z TASK [Failure message if saving crontab failed for before deployment file] *****
2025-08-01T03:52:00.7238737Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:88
2025-08-01T03:52:00.7379557Z fatal: [localhost]: FAILED! => {
2025-08-01T03:52:00.7380198Z     "changed": false,
2025-08-01T03:52:00.7381120Z     "msg": "Custom Error: Failed to save crontab output because the file /tmp/CHG123456789/deploy_crontab_pkrvmjbmru5nbw0_before.txt already exists."
2025-08-01T03:52:00.7382068Z }
2025-08-01T03:52:00.7382209Z 
2025-08-01T03:52:00.7382424Z PLAY RECAP *********************************************************************
2025-08-01T03:52:00.7383165Z localhost                  : ok=6    changed=2    unreachable=0    failed=1    skipped=2    rescued=0    ignored=0   
2025-08-01T03:52:00.7383721Z 
2025-08-01T03:52:00.7812631Z ##[error]Process completed with exit code 2.
2025-08-01T03:52:00.7855136Z ##[group]Run ansible-playbook -vvvvv cronjob_jobs.yaml --tags rollback
2025-08-01T03:52:00.7855645Z [36;1mansible-playbook -vvvvv cronjob_jobs.yaml --tags rollback[0m
2025-08-01T03:52:00.7884301Z shell: /usr/bin/bash -e {0}
2025-08-01T03:52:00.7884519Z env:
2025-08-01T03:52:00.7884753Z   pythonLocation: /opt/hostedtoolcache/Python/3.10.18/x64
2025-08-01T03:52:00.7885138Z   LD_LIBRARY_PATH: /opt/hostedtoolcache/Python/3.10.18/x64/lib
2025-08-01T03:52:00.7885436Z ##[endgroup]
2025-08-01T03:52:01.1190251Z [WARNING]: No inventory was parsed, only implicit localhost is available
2025-08-01T03:52:01.1216892Z [WARNING]: provided hosts list is empty, only localhost is available. Note that
2025-08-01T03:52:01.1217492Z the implicit localhost does not match 'all'
2025-08-01T03:52:01.2029318Z ansible-playbook [core 2.17.13]
2025-08-01T03:52:01.2029720Z   config file = None
2025-08-01T03:52:01.2030521Z   configured module search path = ['/home/runner/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
2025-08-01T03:52:01.2031251Z   ansible python module location = /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible
2025-08-01T03:52:01.2031933Z   ansible collection location = /home/runner/.ansible/collections:/usr/share/ansible/collections
2025-08-01T03:52:01.2032505Z   executable location = /opt/hostedtoolcache/Python/3.10.18/x64/bin/ansible-playbook
2025-08-01T03:52:01.2033082Z   python version = 3.10.18 (main, Jun  4 2025, 04:04:42) [GCC 13.3.0] (/opt/hostedtoolcache/Python/3.10.18/x64/bin/python)
2025-08-01T03:52:01.2033525Z   jinja version = 3.1.6
2025-08-01T03:52:01.2033720Z   libyaml = True
2025-08-01T03:52:01.2033920Z No config file found; using defaults
2025-08-01T03:52:01.2034172Z setting up inventory plugins
2025-08-01T03:52:01.2034416Z Loading collection ansible.builtin from 
2025-08-01T03:52:01.2034831Z host_list declined parsing /etc/ansible/hosts as it did not pass its verify_file() method
2025-08-01T03:52:01.2035394Z Skipping due to inventory source not existing or not being readable by the current user
2025-08-01T03:52:01.2035958Z script declined parsing /etc/ansible/hosts as it did not pass its verify_file() method
2025-08-01T03:52:01.2036490Z auto declined parsing /etc/ansible/hosts as it did not pass its verify_file() method
2025-08-01T03:52:01.2037016Z Skipping due to inventory source not existing or not being readable by the current user
2025-08-01T03:52:01.2037535Z yaml declined parsing /etc/ansible/hosts as it did not pass its verify_file() method
2025-08-01T03:52:01.2038060Z Skipping due to inventory source not existing or not being readable by the current user
2025-08-01T03:52:01.2038581Z ini declined parsing /etc/ansible/hosts as it did not pass its verify_file() method
2025-08-01T03:52:01.2039096Z Skipping due to inventory source not existing or not being readable by the current user
2025-08-01T03:52:01.2039620Z toml declined parsing /etc/ansible/hosts as it did not pass its verify_file() method
2025-08-01T03:52:01.2040604Z Loading callback plugin default of type stdout, v2.0 from /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/plugins/callback/default.py
2025-08-01T03:52:01.2041542Z Attempting to use 'default' callback.
2025-08-01T03:52:01.2041883Z Skipping callback 'default', as we already have a stdout callback.
2025-08-01T03:52:01.2042222Z Attempting to use 'junit' callback.
2025-08-01T03:52:01.2042474Z Attempting to use 'minimal' callback.
2025-08-01T03:52:01.2042795Z Skipping callback 'minimal', as we already have a stdout callback.
2025-08-01T03:52:01.2043136Z Attempting to use 'oneline' callback.
2025-08-01T03:52:01.2043457Z Skipping callback 'oneline', as we already have a stdout callback.
2025-08-01T03:52:01.2043794Z Attempting to use 'tree' callback.
2025-08-01T03:52:01.2043951Z 
2025-08-01T03:52:01.2044130Z PLAYBOOK: cronjob_jobs.yaml ****************************************************
2025-08-01T03:52:01.2044480Z Positional arguments: cronjob_jobs.yaml
2025-08-01T03:52:01.2044744Z verbosity: 5
2025-08-01T03:52:01.2045102Z connection: ssh
2025-08-01T03:52:01.2045293Z become_method: sudo
2025-08-01T03:52:01.2045474Z tags: ('rollback',)
2025-08-01T03:52:01.2045677Z inventory: ('/etc/ansible/hosts',)
2025-08-01T03:52:01.2045896Z forks: 5
2025-08-01T03:52:01.2046074Z 1 plays in cronjob_jobs.yaml
2025-08-01T03:52:01.2046559Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:52:01.2047246Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:52:01.2047693Z Read vars_file 'vars.yaml'
2025-08-01T03:52:01.2048113Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:52:01.2048773Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:52:01.2049209Z Read vars_file 'vars.yaml'
2025-08-01T03:52:01.2049625Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:52:01.2050414Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:52:01.2050849Z Read vars_file 'vars.yaml'
2025-08-01T03:52:01.2050974Z 
2025-08-01T03:52:01.2051135Z PLAY [deployment of cronjobs] **************************************************
2025-08-01T03:52:01.2051671Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:52:01.2052324Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:52:01.2052760Z Read vars_file 'vars.yaml'
2025-08-01T03:52:01.2052880Z 
2025-08-01T03:52:01.2053037Z TASK [Check if directory exists] ***********************************************
2025-08-01T03:52:01.2053563Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:10
2025-08-01T03:52:01.4713478Z <127.0.0.1> ESTABLISH LOCAL CONNECTION FOR USER: runner
2025-08-01T03:52:01.4714070Z <127.0.0.1> EXEC /bin/sh -c 'echo ~runner && sleep 0'
2025-08-01T03:52:01.4715427Z <127.0.0.1> EXEC /bin/sh -c '( umask 77 && mkdir -p "` echo /home/runner/.ansible/tmp `"&& mkdir "` echo /home/runner/.ansible/tmp/ansible-tmp-1754020321.2240531-2587-108977931810934 `" && echo ansible-tmp-1754020321.2240531-2587-108977931810934="` echo /home/runner/.ansible/tmp/ansible-tmp-1754020321.2240531-2587-108977931810934 `" ) && sleep 0'
2025-08-01T03:52:01.4716736Z Including module_utils file ansible/__init__.py
2025-08-01T03:52:01.4717110Z Including module_utils file ansible/module_utils/__init__.py
2025-08-01T03:52:01.4717518Z Including module_utils file ansible/module_utils/basic.py
2025-08-01T03:52:01.4717908Z Including module_utils file ansible/module_utils/_text.py
2025-08-01T03:52:01.4718331Z Including module_utils file ansible/module_utils/common/_utils.py
2025-08-01T03:52:01.4718795Z Including module_utils file ansible/module_utils/common/__init__.py
2025-08-01T03:52:01.4719243Z Including module_utils file ansible/module_utils/common/arg_spec.py
2025-08-01T03:52:01.4720132Z Including module_utils file ansible/module_utils/common/file.py
2025-08-01T03:52:01.4720571Z Including module_utils file ansible/module_utils/common/locale.py
2025-08-01T03:52:01.4721033Z Including module_utils file ansible/module_utils/common/parameters.py
2025-08-01T03:52:01.4721512Z Including module_utils file ansible/module_utils/common/collections.py
2025-08-01T03:52:01.4721976Z Including module_utils file ansible/module_utils/common/process.py
2025-08-01T03:52:01.4722460Z Including module_utils file ansible/module_utils/common/sys_info.py
2025-08-01T03:52:01.4722929Z Including module_utils file ansible/module_utils/common/text/converters.py
2025-08-01T03:52:01.4723425Z Including module_utils file ansible/module_utils/common/text/__init__.py
2025-08-01T03:52:01.4724064Z Including module_utils file ansible/module_utils/common/text/formatters.py
2025-08-01T03:52:01.4724574Z Including module_utils file ansible/module_utils/common/validation.py
2025-08-01T03:52:01.4725054Z Including module_utils file ansible/module_utils/common/warnings.py
2025-08-01T03:52:01.4725503Z Including module_utils file ansible/module_utils/compat/selinux.py
2025-08-01T03:52:01.4725956Z Including module_utils file ansible/module_utils/compat/__init__.py
2025-08-01T03:52:01.4726404Z Including module_utils file ansible/module_utils/distro/__init__.py
2025-08-01T03:52:01.4726848Z Including module_utils file ansible/module_utils/distro/_distro.py
2025-08-01T03:52:01.4727266Z Including module_utils file ansible/module_utils/errors.py
2025-08-01T03:52:01.4727705Z Including module_utils file ansible/module_utils/parsing/convert_bool.py
2025-08-01T03:52:01.4728182Z Including module_utils file ansible/module_utils/parsing/__init__.py
2025-08-01T03:52:01.4728623Z Including module_utils file ansible/module_utils/pycompat24.py
2025-08-01T03:52:01.4729062Z Including module_utils file ansible/module_utils/six/__init__.py
2025-08-01T03:52:01.4729669Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/stat.py
2025-08-01T03:52:01.4730978Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-258493hsxbe1/tmpi8yp_zfm TO /home/runner/.ansible/tmp/ansible-tmp-1754020321.2240531-2587-108977931810934/AnsiballZ_stat.py
2025-08-01T03:52:01.4732359Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754020321.2240531-2587-108977931810934/ /home/runner/.ansible/tmp/ansible-tmp-1754020321.2240531-2587-108977931810934/AnsiballZ_stat.py && sleep 0'
2025-08-01T03:52:01.4733894Z <127.0.0.1> EXEC /bin/sh -c 'sudo -H -S -n  -u root /bin/sh -c '"'"'echo BECOME-SUCCESS-cbcrpvhkebhwdijzdymrgotxihupipgu ; /opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754020321.2240531-2587-108977931810934/AnsiballZ_stat.py'"'"' && sleep 0'
2025-08-01T03:52:01.4735127Z <127.0.0.1> EXEC /bin/sh -c 'rm -f -r /home/runner/.ansible/tmp/ansible-tmp-1754020321.2240531-2587-108977931810934/ > /dev/null 2>&1 && sleep 0'
2025-08-01T03:52:01.4735637Z ok: [localhost] => {
2025-08-01T03:52:01.4735818Z     "changed": false,
2025-08-01T03:52:01.4735998Z     "invocation": {
2025-08-01T03:52:01.4736169Z         "module_args": {
2025-08-01T03:52:01.4736382Z             "checksum_algorithm": "sha1",
2025-08-01T03:52:01.4736621Z             "follow": false,
2025-08-01T03:52:01.4736822Z             "get_attributes": true,
2025-08-01T03:52:01.4737044Z             "get_checksum": true,
2025-08-01T03:52:01.4737249Z             "get_mime": true,
2025-08-01T03:52:01.4737463Z             "path": "/tmp/CHG123456789"
2025-08-01T03:52:01.4737678Z         }
2025-08-01T03:52:01.4737821Z     },
2025-08-01T03:52:01.4737961Z     "stat": {
2025-08-01T03:52:01.4738132Z         "atime": 1754020316.6043227,
2025-08-01T03:52:01.4738342Z         "attr_flags": "e",
2025-08-01T03:52:01.4738539Z         "attributes": [
2025-08-01T03:52:01.4738730Z             "extents"
2025-08-01T03:52:01.4738892Z         ],
2025-08-01T03:52:01.4739051Z         "block_size": 4096,
2025-08-01T03:52:01.4739385Z         "blocks": 8,
2025-08-01T03:52:01.4739571Z         "charset": "binary",
2025-08-01T03:52:01.4739937Z         "ctime": 1754020318.733304,
2025-08-01T03:52:01.4740179Z         "dev": 2049,
2025-08-01T03:52:01.4740356Z         "device_type": 0,
2025-08-01T03:52:01.4740556Z         "executable": true,
2025-08-01T03:52:01.4740748Z         "exists": true,
2025-08-01T03:52:01.4740920Z         "gid": 0,
2025-08-01T03:52:01.4741083Z         "gr_name": "root",
2025-08-01T03:52:01.4741283Z         "inode": 801305,
2025-08-01T03:52:01.4741478Z         "isblk": false,
2025-08-01T03:52:01.4741652Z         "ischr": false,
2025-08-01T03:52:01.4741828Z         "isdir": true,
2025-08-01T03:52:01.4742005Z         "isfifo": false,
2025-08-01T03:52:01.4742186Z         "isgid": false,
2025-08-01T03:52:01.4742351Z         "islnk": false,
2025-08-01T03:52:01.4742641Z         "isreg": false,
2025-08-01T03:52:01.4742815Z         "issock": false,
2025-08-01T03:52:01.4742994Z         "isuid": false,
2025-08-01T03:52:01.4743194Z         "mimetype": "inode/directory",
2025-08-01T03:52:01.4743416Z         "mode": "0755",
2025-08-01T03:52:01.4743592Z         "mtime": 1754020318.733304,
2025-08-01T03:52:01.4743786Z         "nlink": 2,
2025-08-01T03:52:01.4743966Z         "path": "/tmp/CHG123456789",
2025-08-01T03:52:01.4744180Z         "pw_name": "root",
2025-08-01T03:52:01.4744371Z         "readable": true,
2025-08-01T03:52:01.4744553Z         "rgrp": true,
2025-08-01T03:52:01.4744732Z         "roth": true,
2025-08-01T03:52:01.4744893Z         "rusr": true,
2025-08-01T03:52:01.4745058Z         "size": 4096,
2025-08-01T03:52:01.4745215Z         "uid": 0,
2025-08-01T03:52:01.4745387Z         "version": "1835074869",
2025-08-01T03:52:01.4745589Z         "wgrp": false,
2025-08-01T03:52:01.4745757Z         "woth": false,
2025-08-01T03:52:01.4745936Z         "writeable": true,
2025-08-01T03:52:01.4746120Z         "wusr": true,
2025-08-01T03:52:01.4746291Z         "xgrp": true,
2025-08-01T03:52:01.4746452Z         "xoth": true,
2025-08-01T03:52:01.4746624Z         "xusr": true
2025-08-01T03:52:01.4746782Z     }
2025-08-01T03:52:01.4746927Z }
2025-08-01T03:52:01.4747334Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:52:01.4748023Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:52:01.4748475Z Read vars_file 'vars.yaml'
2025-08-01T03:52:01.4748607Z 
2025-08-01T03:52:01.4748777Z TASK [Show result if directory exists] *****************************************
2025-08-01T03:52:01.4749346Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:18
2025-08-01T03:52:01.5031868Z ok: [localhost] => {
2025-08-01T03:52:01.5032277Z     "msg": "Directory exists at /tmp/CHG123456789"
2025-08-01T03:52:01.5032720Z }
2025-08-01T03:52:01.5033182Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:52:01.5033980Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:52:01.5034496Z Read vars_file 'vars.yaml'
2025-08-01T03:52:01.5034654Z 
2025-08-01T03:52:01.5034856Z TASK [Ensure to create "/tmp/CHG123456789" directory"] *************************
2025-08-01T03:52:01.5035482Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:26
2025-08-01T03:52:01.5150179Z skipping: [localhost] => {
2025-08-01T03:52:01.5150552Z     "changed": false,
2025-08-01T03:52:01.5150932Z     "false_condition": "not dir_stat.stat.exists",
2025-08-01T03:52:01.5151246Z     "skip_reason": "Conditional result was False"
2025-08-01T03:52:01.5151495Z }
2025-08-01T03:52:01.5151932Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:52:01.5152650Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:52:01.5153318Z Read vars_file 'vars.yaml'
2025-08-01T03:52:01.5153453Z 
2025-08-01T03:52:01.5153598Z TASK [Get the hostname] ********************************************************
2025-08-01T03:52:01.5154108Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:36
2025-08-01T03:52:01.8049153Z <127.0.0.1> ESTABLISH LOCAL CONNECTION FOR USER: runner
2025-08-01T03:52:01.8049940Z <127.0.0.1> EXEC /bin/sh -c 'echo ~runner && sleep 0'
2025-08-01T03:52:01.8052233Z <127.0.0.1> EXEC /bin/sh -c '( umask 77 && mkdir -p "` echo /home/runner/.ansible/tmp `"&& mkdir "` echo /home/runner/.ansible/tmp/ansible-tmp-1754020321.5270817-2618-208339406991148 `" && echo ansible-tmp-1754020321.5270817-2618-208339406991148="` echo /home/runner/.ansible/tmp/ansible-tmp-1754020321.5270817-2618-208339406991148 `" ) && sleep 0'
2025-08-01T03:52:01.8054283Z Including module_utils file ansible/__init__.py
2025-08-01T03:52:01.8054870Z Including module_utils file ansible/module_utils/__init__.py
2025-08-01T03:52:01.8055533Z Including module_utils file ansible/module_utils/basic.py
2025-08-01T03:52:01.8056153Z Including module_utils file ansible/module_utils/_text.py
2025-08-01T03:52:01.8056798Z Including module_utils file ansible/module_utils/common/_utils.py
2025-08-01T03:52:01.8057504Z Including module_utils file ansible/module_utils/common/__init__.py
2025-08-01T03:52:01.8058221Z Including module_utils file ansible/module_utils/common/arg_spec.py
2025-08-01T03:52:01.8058973Z Including module_utils file ansible/module_utils/common/collections.py
2025-08-01T03:52:01.8059685Z Including module_utils file ansible/module_utils/common/file.py
2025-08-01T03:52:01.8060534Z Including module_utils file ansible/module_utils/common/locale.py
2025-08-01T03:52:01.8061267Z Including module_utils file ansible/module_utils/common/parameters.py
2025-08-01T03:52:01.8061750Z Including module_utils file ansible/module_utils/common/process.py
2025-08-01T03:52:01.8062171Z Including module_utils file ansible/module_utils/common/sys_info.py
2025-08-01T03:52:01.8062602Z Including module_utils file ansible/module_utils/common/text/converters.py
2025-08-01T03:52:01.8063050Z Including module_utils file ansible/module_utils/common/text/__init__.py
2025-08-01T03:52:01.8063486Z Including module_utils file ansible/module_utils/common/text/formatters.py
2025-08-01T03:52:01.8063906Z Including module_utils file ansible/module_utils/common/validation.py
2025-08-01T03:52:01.8064311Z Including module_utils file ansible/module_utils/common/warnings.py
2025-08-01T03:52:01.8064698Z Including module_utils file ansible/module_utils/compat/selinux.py
2025-08-01T03:52:01.8065090Z Including module_utils file ansible/module_utils/compat/__init__.py
2025-08-01T03:52:01.8065471Z Including module_utils file ansible/module_utils/distro/__init__.py
2025-08-01T03:52:01.8065862Z Including module_utils file ansible/module_utils/distro/_distro.py
2025-08-01T03:52:01.8066228Z Including module_utils file ansible/module_utils/errors.py
2025-08-01T03:52:01.8066621Z Including module_utils file ansible/module_utils/parsing/convert_bool.py
2025-08-01T03:52:01.8068097Z Including module_utils file ansible/module_utils/parsing/__init__.py
2025-08-01T03:52:01.8068870Z Including module_utils file ansible/module_utils/pycompat24.py
2025-08-01T03:52:01.8069579Z Including module_utils file ansible/module_utils/six/__init__.py
2025-08-01T03:52:01.8070758Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/command.py
2025-08-01T03:52:01.8072400Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-258493hsxbe1/tmpip0u47sp TO /home/runner/.ansible/tmp/ansible-tmp-1754020321.5270817-2618-208339406991148/AnsiballZ_command.py
2025-08-01T03:52:01.8074663Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754020321.5270817-2618-208339406991148/ /home/runner/.ansible/tmp/ansible-tmp-1754020321.5270817-2618-208339406991148/AnsiballZ_command.py && sleep 0'
2025-08-01T03:52:01.8077684Z <127.0.0.1> EXEC /bin/sh -c 'sudo -H -S -n  -u root /bin/sh -c '"'"'echo BECOME-SUCCESS-ympawnkimyesvmkvrkzqrfczmbgannea ; /opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754020321.5270817-2618-208339406991148/AnsiballZ_command.py'"'"' && sleep 0'
2025-08-01T03:52:01.8080158Z <127.0.0.1> EXEC /bin/sh -c 'rm -f -r /home/runner/.ansible/tmp/ansible-tmp-1754020321.5270817-2618-208339406991148/ > /dev/null 2>&1 && sleep 0'
2025-08-01T03:52:01.8081082Z changed: [localhost] => {
2025-08-01T03:52:01.8081428Z     "changed": true,
2025-08-01T03:52:01.8081748Z     "cmd": "hostname",
2025-08-01T03:52:01.8082068Z     "delta": "0:00:00.003551",
2025-08-01T03:52:01.8082421Z     "end": "2025-08-01 03:52:01.779821",
2025-08-01T03:52:01.8082803Z     "invocation": {
2025-08-01T03:52:01.8083276Z         "module_args": {
2025-08-01T03:52:01.8083639Z             "_raw_params": "hostname",
2025-08-01T03:52:01.8084029Z             "_uses_shell": true,
2025-08-01T03:52:01.8084397Z             "argv": null,
2025-08-01T03:52:01.8084716Z             "chdir": null,
2025-08-01T03:52:01.8085061Z             "creates": null,
2025-08-01T03:52:01.8085412Z             "executable": null,
2025-08-01T03:52:01.8085800Z             "expand_argument_vars": true,
2025-08-01T03:52:01.8086206Z             "removes": null,
2025-08-01T03:52:01.8086542Z             "stdin": null,
2025-08-01T03:52:01.8086890Z             "stdin_add_newline": true,
2025-08-01T03:52:01.8087286Z             "strip_empty_ends": true
2025-08-01T03:52:01.8087654Z         }
2025-08-01T03:52:01.8087899Z     },
2025-08-01T03:52:01.8088157Z     "msg": "",
2025-08-01T03:52:01.8088423Z     "rc": 0,
2025-08-01T03:52:01.8088713Z     "start": "2025-08-01 03:52:01.776270",
2025-08-01T03:52:01.8089087Z     "stderr": "",
2025-08-01T03:52:01.8089389Z     "stderr_lines": [],
2025-08-01T03:52:01.8089965Z     "stdout": "pkrvmjbmru5nbw0",
2025-08-01T03:52:01.8090363Z     "stdout_lines": [
2025-08-01T03:52:01.8090700Z         "pkrvmjbmru5nbw0"
2025-08-01T03:52:01.8091027Z     ]
2025-08-01T03:52:01.8091279Z }
2025-08-01T03:52:01.8091983Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:52:01.8093200Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:52:01.8094004Z Read vars_file 'vars.yaml'
2025-08-01T03:52:01.8094248Z 
2025-08-01T03:52:01.8094569Z TASK [check existence of rollback before file] *********************************
2025-08-01T03:52:01.8095557Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:57
2025-08-01T03:52:02.0100631Z <127.0.0.1> ESTABLISH LOCAL CONNECTION FOR USER: runner
2025-08-01T03:52:02.0101062Z <127.0.0.1> EXEC /bin/sh -c 'echo ~runner && sleep 0'
2025-08-01T03:52:02.0102363Z <127.0.0.1> EXEC /bin/sh -c '( umask 77 && mkdir -p "` echo /home/runner/.ansible/tmp `"&& mkdir "` echo /home/runner/.ansible/tmp/ansible-tmp-1754020321.824562-2647-156925094243154 `" && echo ansible-tmp-1754020321.824562-2647-156925094243154="` echo /home/runner/.ansible/tmp/ansible-tmp-1754020321.824562-2647-156925094243154 `" ) && sleep 0'
2025-08-01T03:52:02.0103789Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/stat.py
2025-08-01T03:52:02.0104760Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-258493hsxbe1/tmphdgkq19q TO /home/runner/.ansible/tmp/ansible-tmp-1754020321.824562-2647-156925094243154/AnsiballZ_stat.py
2025-08-01T03:52:02.0106285Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754020321.824562-2647-156925094243154/ /home/runner/.ansible/tmp/ansible-tmp-1754020321.824562-2647-156925094243154/AnsiballZ_stat.py && sleep 0'
2025-08-01T03:52:02.0107872Z <127.0.0.1> EXEC /bin/sh -c 'sudo -H -S -n  -u root /bin/sh -c '"'"'echo BECOME-SUCCESS-jszalovohivvffjotlyjvscpcdsoahgj ; /opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754020321.824562-2647-156925094243154/AnsiballZ_stat.py'"'"' && sleep 0'
2025-08-01T03:52:02.0109413Z <127.0.0.1> EXEC /bin/sh -c 'rm -f -r /home/runner/.ansible/tmp/ansible-tmp-1754020321.824562-2647-156925094243154/ > /dev/null 2>&1 && sleep 0'
2025-08-01T03:52:02.0118330Z ok: [localhost] => {
2025-08-01T03:52:02.0118648Z     "changed": false,
2025-08-01T03:52:02.0118988Z     "invocation": {
2025-08-01T03:52:02.0119191Z         "module_args": {
2025-08-01T03:52:02.0119415Z             "checksum_algorithm": "sha1",
2025-08-01T03:52:02.0119662Z             "follow": false,
2025-08-01T03:52:02.0120145Z             "get_attributes": true,
2025-08-01T03:52:02.0120401Z             "get_checksum": true,
2025-08-01T03:52:02.0120611Z             "get_mime": true,
2025-08-01T03:52:02.0121129Z             "path": "/tmp/CHG123456789/rollback_crontab_pkrvmjbmru5nbw0_before.txt"
2025-08-01T03:52:02.0121479Z         }
2025-08-01T03:52:02.0121634Z     },
2025-08-01T03:52:02.0121787Z     "stat": {
2025-08-01T03:52:02.0121969Z         "exists": false
2025-08-01T03:52:02.0122140Z     }
2025-08-01T03:52:02.0122289Z }
2025-08-01T03:52:02.0122705Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:52:02.0123414Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:52:02.0123869Z Read vars_file 'vars.yaml'
2025-08-01T03:52:02.0124004Z 
2025-08-01T03:52:02.0124189Z TASK [check existence of rollback after file] **********************************
2025-08-01T03:52:02.0124742Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:64
2025-08-01T03:52:02.2069346Z <127.0.0.1> ESTABLISH LOCAL CONNECTION FOR USER: runner
2025-08-01T03:52:02.2070136Z <127.0.0.1> EXEC /bin/sh -c 'echo ~runner && sleep 0'
2025-08-01T03:52:02.2071327Z <127.0.0.1> EXEC /bin/sh -c '( umask 77 && mkdir -p "` echo /home/runner/.ansible/tmp `"&& mkdir "` echo /home/runner/.ansible/tmp/ansible-tmp-1754020322.0274084-2674-255733669614857 `" && echo ansible-tmp-1754020322.0274084-2674-255733669614857="` echo /home/runner/.ansible/tmp/ansible-tmp-1754020322.0274084-2674-255733669614857 `" ) && sleep 0'
2025-08-01T03:52:02.2072733Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/stat.py
2025-08-01T03:52:02.2073644Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-258493hsxbe1/tmpvsu4_oh4 TO /home/runner/.ansible/tmp/ansible-tmp-1754020322.0274084-2674-255733669614857/AnsiballZ_stat.py
2025-08-01T03:52:02.2074889Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754020322.0274084-2674-255733669614857/ /home/runner/.ansible/tmp/ansible-tmp-1754020322.0274084-2674-255733669614857/AnsiballZ_stat.py && sleep 0'
2025-08-01T03:52:02.2076456Z <127.0.0.1> EXEC /bin/sh -c 'sudo -H -S -n  -u root /bin/sh -c '"'"'echo BECOME-SUCCESS-dzhcpplvppeechdmllrchwjlexpckiua ; /opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754020322.0274084-2674-255733669614857/AnsiballZ_stat.py'"'"' && sleep 0'
2025-08-01T03:52:02.2077701Z <127.0.0.1> EXEC /bin/sh -c 'rm -f -r /home/runner/.ansible/tmp/ansible-tmp-1754020322.0274084-2674-255733669614857/ > /dev/null 2>&1 && sleep 0'
2025-08-01T03:52:02.2078212Z ok: [localhost] => {
2025-08-01T03:52:02.2078396Z     "changed": false,
2025-08-01T03:52:02.2078577Z     "invocation": {
2025-08-01T03:52:02.2078762Z         "module_args": {
2025-08-01T03:52:02.2078965Z             "checksum_algorithm": "sha1",
2025-08-01T03:52:02.2079206Z             "follow": false,
2025-08-01T03:52:02.2079412Z             "get_attributes": true,
2025-08-01T03:52:02.2079637Z             "get_checksum": true,
2025-08-01T03:52:02.2080020Z             "get_mime": true,
2025-08-01T03:52:02.2080348Z             "path": "/tmp/CHG123456789/rollback_crontab_pkrvmjbmru5nbw0_after.txt"
2025-08-01T03:52:02.2080671Z         }
2025-08-01T03:52:02.2081077Z     },
2025-08-01T03:52:02.2081226Z     "stat": {
2025-08-01T03:52:02.2081400Z         "exists": false
2025-08-01T03:52:02.2081583Z     }
2025-08-01T03:52:02.2081726Z }
2025-08-01T03:52:02.2082129Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:52:02.2082814Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:52:02.2083269Z Read vars_file 'vars.yaml'
2025-08-01T03:52:02.2083404Z 
2025-08-01T03:52:02.2083576Z TASK [Run crontab -l and allow errors] *****************************************
2025-08-01T03:52:02.2084124Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:71
2025-08-01T03:52:02.3907984Z <127.0.0.1> ESTABLISH LOCAL CONNECTION FOR USER: runner
2025-08-01T03:52:02.3908889Z <127.0.0.1> EXEC /bin/sh -c 'echo ~runner && sleep 0'
2025-08-01T03:52:02.3911018Z <127.0.0.1> EXEC /bin/sh -c '( umask 77 && mkdir -p "` echo /home/runner/.ansible/tmp `"&& mkdir "` echo /home/runner/.ansible/tmp/ansible-tmp-1754020322.217904-2701-134438127117295 `" && echo ansible-tmp-1754020322.217904-2701-134438127117295="` echo /home/runner/.ansible/tmp/ansible-tmp-1754020322.217904-2701-134438127117295 `" ) && sleep 0'
2025-08-01T03:52:02.3913321Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/command.py
2025-08-01T03:52:02.3914903Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-258493hsxbe1/tmpfkwjv6by TO /home/runner/.ansible/tmp/ansible-tmp-1754020322.217904-2701-134438127117295/AnsiballZ_command.py
2025-08-01T03:52:02.3917064Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754020322.217904-2701-134438127117295/ /home/runner/.ansible/tmp/ansible-tmp-1754020322.217904-2701-134438127117295/AnsiballZ_command.py && sleep 0'
2025-08-01T03:52:02.3919952Z <127.0.0.1> EXEC /bin/sh -c 'sudo -H -S -n  -u root /bin/sh -c '"'"'echo BECOME-SUCCESS-iomzxczsosfsjuclzxngcwwmbfbujpgj ; /opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754020322.217904-2701-134438127117295/AnsiballZ_command.py'"'"' && sleep 0'
2025-08-01T03:52:02.3922168Z <127.0.0.1> EXEC /bin/sh -c 'rm -f -r /home/runner/.ansible/tmp/ansible-tmp-1754020322.217904-2701-134438127117295/ > /dev/null 2>&1 && sleep 0'
2025-08-01T03:52:02.3923070Z changed: [localhost] => {
2025-08-01T03:52:02.3923425Z     "changed": true,
2025-08-01T03:52:02.3923732Z     "cmd": [
2025-08-01T03:52:02.3924022Z         "crontab",
2025-08-01T03:52:02.3924195Z         "-l"
2025-08-01T03:52:02.3924354Z     ],
2025-08-01T03:52:02.3924515Z     "delta": "0:00:00.002896",
2025-08-01T03:52:02.3924729Z     "end": "2025-08-01 03:52:02.368962",
2025-08-01T03:52:02.3924980Z     "failed_when_result": false,
2025-08-01T03:52:02.3925198Z     "invocation": {
2025-08-01T03:52:02.3925384Z         "module_args": {
2025-08-01T03:52:02.3925589Z             "_raw_params": "crontab -l",
2025-08-01T03:52:02.3925835Z             "_uses_shell": false,
2025-08-01T03:52:02.3926040Z             "argv": null,
2025-08-01T03:52:02.3926242Z             "chdir": null,
2025-08-01T03:52:02.3926438Z             "creates": null,
2025-08-01T03:52:02.3926649Z             "executable": null,
2025-08-01T03:52:02.3926866Z             "expand_argument_vars": true,
2025-08-01T03:52:02.3927106Z             "removes": null,
2025-08-01T03:52:02.3927307Z             "stdin": null,
2025-08-01T03:52:02.3927507Z             "stdin_add_newline": true,
2025-08-01T03:52:02.3927750Z             "strip_empty_ends": true
2025-08-01T03:52:02.3927962Z         }
2025-08-01T03:52:02.3928114Z     },
2025-08-01T03:52:02.3928258Z     "msg": "",
2025-08-01T03:52:02.3928421Z     "rc": 0,
2025-08-01T03:52:02.3928584Z     "start": "2025-08-01 03:52:02.366066",
2025-08-01T03:52:02.3928816Z     "stderr": "",
2025-08-01T03:52:02.3928986Z     "stderr_lines": [],
2025-08-01T03:52:02.3929341Z     "stdout": "#Ansible: Log current date every minute\n* 0 * * * /usr/bin/date >> /tmp/date_log2.txt",
2025-08-01T03:52:02.3930163Z     "stdout_lines": [
2025-08-01T03:52:02.3930380Z         "#Ansible: Log current date every minute",
2025-08-01T03:52:02.3930658Z         "* 0 * * * /usr/bin/date >> /tmp/date_log2.txt"
2025-08-01T03:52:02.3930891Z     ]
2025-08-01T03:52:02.3931039Z }
2025-08-01T03:52:02.3931440Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:52:02.3932156Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:52:02.3932613Z Read vars_file 'vars.yaml'
2025-08-01T03:52:02.3932745Z 
2025-08-01T03:52:02.3932932Z TASK [Save crontab output to file (even if empty) for before rollback] *********
2025-08-01T03:52:02.3933625Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:98
2025-08-01T03:52:02.8300650Z <127.0.0.1> ESTABLISH LOCAL CONNECTION FOR USER: runner
2025-08-01T03:52:02.8301079Z <127.0.0.1> EXEC /bin/sh -c 'echo ~runner && sleep 0'
2025-08-01T03:52:02.8302215Z <127.0.0.1> EXEC /bin/sh -c '( umask 77 && mkdir -p "` echo /home/runner/.ansible/tmp `"&& mkdir "` echo /home/runner/.ansible/tmp/ansible-tmp-1754020322.407139-2729-78283893487470 `" && echo ansible-tmp-1754020322.407139-2729-78283893487470="` echo /home/runner/.ansible/tmp/ansible-tmp-1754020322.407139-2729-78283893487470 `" ) && sleep 0'
2025-08-01T03:52:02.8303540Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/stat.py
2025-08-01T03:52:02.8304441Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-258493hsxbe1/tmpdh3gxzzb TO /home/runner/.ansible/tmp/ansible-tmp-1754020322.407139-2729-78283893487470/AnsiballZ_stat.py
2025-08-01T03:52:02.8305673Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754020322.407139-2729-78283893487470/ /home/runner/.ansible/tmp/ansible-tmp-1754020322.407139-2729-78283893487470/AnsiballZ_stat.py && sleep 0'
2025-08-01T03:52:02.8307203Z <127.0.0.1> EXEC /bin/sh -c 'sudo -H -S -n  -u root /bin/sh -c '"'"'echo BECOME-SUCCESS-qkgorlzttnzwvrhekzhsuotvdbvzfyik ; /opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754020322.407139-2729-78283893487470/AnsiballZ_stat.py'"'"' && sleep 0'
2025-08-01T03:52:02.8308563Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-258493hsxbe1/.ejcbpz48 TO /home/runner/.ansible/tmp/ansible-tmp-1754020322.407139-2729-78283893487470/.source.txt
2025-08-01T03:52:02.8309973Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754020322.407139-2729-78283893487470/ /home/runner/.ansible/tmp/ansible-tmp-1754020322.407139-2729-78283893487470/.source.txt && sleep 0'
2025-08-01T03:52:02.8310952Z Including module_utils file ansible/__init__.py
2025-08-01T03:52:02.8311305Z Including module_utils file ansible/module_utils/__init__.py
2025-08-01T03:52:02.8311663Z Including module_utils file ansible/module_utils/basic.py
2025-08-01T03:52:02.8312011Z Including module_utils file ansible/module_utils/_text.py
2025-08-01T03:52:02.8312368Z Including module_utils file ansible/module_utils/common/_utils.py
2025-08-01T03:52:02.8312768Z Including module_utils file ansible/module_utils/common/__init__.py
2025-08-01T03:52:02.8313167Z Including module_utils file ansible/module_utils/common/arg_spec.py
2025-08-01T03:52:02.8313544Z Including module_utils file ansible/module_utils/common/file.py
2025-08-01T03:52:02.8313928Z Including module_utils file ansible/module_utils/common/locale.py
2025-08-01T03:52:02.8314322Z Including module_utils file ansible/module_utils/common/parameters.py
2025-08-01T03:52:02.8314741Z Including module_utils file ansible/module_utils/common/collections.py
2025-08-01T03:52:02.8315154Z Including module_utils file ansible/module_utils/common/process.py
2025-08-01T03:52:02.8315546Z Including module_utils file ansible/module_utils/common/sys_info.py
2025-08-01T03:52:02.8315964Z Including module_utils file ansible/module_utils/common/text/converters.py
2025-08-01T03:52:02.8316648Z Including module_utils file ansible/module_utils/common/text/__init__.py
2025-08-01T03:52:02.8317097Z Including module_utils file ansible/module_utils/common/text/formatters.py
2025-08-01T03:52:02.8317533Z Including module_utils file ansible/module_utils/common/validation.py
2025-08-01T03:52:02.8317933Z Including module_utils file ansible/module_utils/common/warnings.py
2025-08-01T03:52:02.8318325Z Including module_utils file ansible/module_utils/compat/selinux.py
2025-08-01T03:52:02.8318709Z Including module_utils file ansible/module_utils/compat/__init__.py
2025-08-01T03:52:02.8319123Z Including module_utils file ansible/module_utils/distro/__init__.py
2025-08-01T03:52:02.8319527Z Including module_utils file ansible/module_utils/distro/_distro.py
2025-08-01T03:52:02.8320330Z Including module_utils file ansible/module_utils/errors.py
2025-08-01T03:52:02.8320740Z Including module_utils file ansible/module_utils/parsing/convert_bool.py
2025-08-01T03:52:02.8321171Z Including module_utils file ansible/module_utils/parsing/__init__.py
2025-08-01T03:52:02.8321571Z Including module_utils file ansible/module_utils/pycompat24.py
2025-08-01T03:52:02.8321947Z Including module_utils file ansible/module_utils/six/__init__.py
2025-08-01T03:52:02.8322488Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/copy.py
2025-08-01T03:52:02.8323374Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-258493hsxbe1/tmpeibangaf TO /home/runner/.ansible/tmp/ansible-tmp-1754020322.407139-2729-78283893487470/AnsiballZ_copy.py
2025-08-01T03:52:02.8324591Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754020322.407139-2729-78283893487470/ /home/runner/.ansible/tmp/ansible-tmp-1754020322.407139-2729-78283893487470/AnsiballZ_copy.py && sleep 0'
2025-08-01T03:52:02.8326141Z <127.0.0.1> EXEC /bin/sh -c 'sudo -H -S -n  -u root /bin/sh -c '"'"'echo BECOME-SUCCESS-iwmdrudvzbudcexakvdmfjjvzqwxmapw ; /opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754020322.407139-2729-78283893487470/AnsiballZ_copy.py'"'"' && sleep 0'
2025-08-01T03:52:02.8327383Z <127.0.0.1> EXEC /bin/sh -c 'rm -f -r /home/runner/.ansible/tmp/ansible-tmp-1754020322.407139-2729-78283893487470/ > /dev/null 2>&1 && sleep 0'
2025-08-01T03:52:02.8327886Z changed: [localhost] => {
2025-08-01T03:52:02.8328087Z     "changed": true,
2025-08-01T03:52:02.8328320Z     "checksum": "65dd1caa04915cb7355ca0df991d5b5f4903c857",
2025-08-01T03:52:02.8328709Z     "dest": "/tmp/CHG123456789/rollback_crontab_pkrvmjbmru5nbw0_before.txt",
2025-08-01T03:52:02.8329022Z     "diff": [],
2025-08-01T03:52:02.8329188Z     "gid": 0,
2025-08-01T03:52:02.8329352Z     "group": "root",
2025-08-01T03:52:02.8329523Z     "invocation": {
2025-08-01T03:52:02.8329705Z         "module_args": {
2025-08-01T03:52:02.8330269Z             "_original_basename": ".ejcbpz48",
2025-08-01T03:52:02.8330684Z             "attributes": null,
2025-08-01T03:52:02.8330908Z             "backup": false,
2025-08-01T03:52:02.8331167Z             "checksum": "65dd1caa04915cb7355ca0df991d5b5f4903c857",
2025-08-01T03:52:02.8331438Z             "content": null,
2025-08-01T03:52:02.8331743Z             "dest": "/tmp/CHG123456789/rollback_crontab_pkrvmjbmru5nbw0_before.txt",
2025-08-01T03:52:02.8332082Z             "directory_mode": null,
2025-08-01T03:52:02.8332289Z             "follow": false,
2025-08-01T03:52:02.8332485Z             "force": true,
2025-08-01T03:52:02.8332667Z             "group": null,
2025-08-01T03:52:02.8332861Z             "local_follow": null,
2025-08-01T03:52:02.8333063Z             "mode": "0644",
2025-08-01T03:52:02.8333252Z             "owner": null,
2025-08-01T03:52:02.8333433Z             "remote_src": null,
2025-08-01T03:52:02.8333632Z             "selevel": null,
2025-08-01T03:52:02.8333820Z             "serole": null,
2025-08-01T03:52:02.8334006Z             "setype": null,
2025-08-01T03:52:02.8334192Z             "seuser": null,
2025-08-01T03:52:02.8334695Z             "src": "/home/runner/.ansible/tmp/ansible-tmp-1754020322.407139-2729-78283893487470/.source.txt",
2025-08-01T03:52:02.8335099Z             "unsafe_writes": false,
2025-08-01T03:52:02.8335303Z             "validate": null
2025-08-01T03:52:02.8335486Z         }
2025-08-01T03:52:02.8335627Z     },
2025-08-01T03:52:02.8335812Z     "md5sum": "c771e297db3f23f637968ad749b61ede",
2025-08-01T03:52:02.8336044Z     "mode": "0644",
2025-08-01T03:52:02.8336214Z     "owner": "root",
2025-08-01T03:52:02.8336383Z     "size": 86,
2025-08-01T03:52:02.8336714Z     "src": "/home/runner/.ansible/tmp/ansible-tmp-1754020322.407139-2729-78283893487470/.source.txt",
2025-08-01T03:52:02.8337099Z     "state": "file",
2025-08-01T03:52:02.8337261Z     "uid": 0
2025-08-01T03:52:02.8337414Z }
2025-08-01T03:52:02.8337911Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:52:02.8338594Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:52:02.8339036Z Read vars_file 'vars.yaml'
2025-08-01T03:52:02.8339172Z 
2025-08-01T03:52:02.8339362Z TASK [Failure message if saving crontab failed for before rollback file] *******
2025-08-01T03:52:02.8340142Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:107
2025-08-01T03:52:02.8412609Z skipping: [localhost] => {
2025-08-01T03:52:02.8412986Z     "changed": false,
2025-08-01T03:52:02.8413449Z     "false_condition": "rollback_before_stat.stat.exists",
2025-08-01T03:52:02.8413927Z     "skip_reason": "Conditional result was False"
2025-08-01T03:52:02.8414325Z }
2025-08-01T03:52:02.8414990Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:52:02.8416164Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:52:02.8416911Z Read vars_file 'vars.yaml'
2025-08-01T03:52:02.8417141Z 
2025-08-01T03:52:02.8417370Z TASK [Removes a cron job] ******************************************************
2025-08-01T03:52:02.8418208Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:132
2025-08-01T03:52:03.1567229Z <127.0.0.1> ESTABLISH LOCAL CONNECTION FOR USER: runner
2025-08-01T03:52:03.1567846Z <127.0.0.1> EXEC /bin/sh -c 'echo ~runner && sleep 0'
2025-08-01T03:52:03.1569193Z <127.0.0.1> EXEC /bin/sh -c '( umask 77 && mkdir -p "` echo /home/runner/.ansible/tmp `"&& mkdir "` echo /home/runner/.ansible/tmp/ansible-tmp-1754020322.865476-2771-196276231975880 `" && echo ansible-tmp-1754020322.865476-2771-196276231975880="` echo /home/runner/.ansible/tmp/ansible-tmp-1754020322.865476-2771-196276231975880 `" ) && sleep 0'
2025-08-01T03:52:03.1570695Z Including module_utils file ansible/__init__.py
2025-08-01T03:52:03.1571034Z Including module_utils file ansible/module_utils/__init__.py
2025-08-01T03:52:03.1571412Z Including module_utils file ansible/module_utils/basic.py
2025-08-01T03:52:03.1571753Z Including module_utils file ansible/module_utils/_text.py
2025-08-01T03:52:03.1572124Z Including module_utils file ansible/module_utils/common/_utils.py
2025-08-01T03:52:03.1572536Z Including module_utils file ansible/module_utils/common/__init__.py
2025-08-01T03:52:03.1572956Z Including module_utils file ansible/module_utils/common/arg_spec.py
2025-08-01T03:52:03.1573377Z Including module_utils file ansible/module_utils/common/file.py
2025-08-01T03:52:03.1573782Z Including module_utils file ansible/module_utils/common/locale.py
2025-08-01T03:52:03.1574213Z Including module_utils file ansible/module_utils/common/parameters.py
2025-08-01T03:52:03.1574655Z Including module_utils file ansible/module_utils/common/collections.py
2025-08-01T03:52:03.1575094Z Including module_utils file ansible/module_utils/common/process.py
2025-08-01T03:52:03.1575521Z Including module_utils file ansible/module_utils/common/sys_info.py
2025-08-01T03:52:03.1576193Z Including module_utils file ansible/module_utils/common/text/converters.py
2025-08-01T03:52:03.1576655Z Including module_utils file ansible/module_utils/common/text/__init__.py
2025-08-01T03:52:03.1577107Z Including module_utils file ansible/module_utils/common/text/formatters.py
2025-08-01T03:52:03.1577560Z Including module_utils file ansible/module_utils/common/validation.py
2025-08-01T03:52:03.1577981Z Including module_utils file ansible/module_utils/common/warnings.py
2025-08-01T03:52:03.1578401Z Including module_utils file ansible/module_utils/compat/selinux.py
2025-08-01T03:52:03.1578822Z Including module_utils file ansible/module_utils/compat/__init__.py
2025-08-01T03:52:03.1579233Z Including module_utils file ansible/module_utils/distro/__init__.py
2025-08-01T03:52:03.1579980Z Including module_utils file ansible/module_utils/distro/_distro.py
2025-08-01T03:52:03.1580413Z Including module_utils file ansible/module_utils/errors.py
2025-08-01T03:52:03.1580846Z Including module_utils file ansible/module_utils/parsing/convert_bool.py
2025-08-01T03:52:03.1581307Z Including module_utils file ansible/module_utils/parsing/__init__.py
2025-08-01T03:52:03.1581724Z Including module_utils file ansible/module_utils/pycompat24.py
2025-08-01T03:52:03.1582133Z Including module_utils file ansible/module_utils/six/__init__.py
2025-08-01T03:52:03.1582699Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/cron.py
2025-08-01T03:52:03.1583653Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-258493hsxbe1/tmpvg_dutnk TO /home/runner/.ansible/tmp/ansible-tmp-1754020322.865476-2771-196276231975880/AnsiballZ_cron.py
2025-08-01T03:52:03.1584879Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754020322.865476-2771-196276231975880/ /home/runner/.ansible/tmp/ansible-tmp-1754020322.865476-2771-196276231975880/AnsiballZ_cron.py && sleep 0'
2025-08-01T03:52:03.1586416Z <127.0.0.1> EXEC /bin/sh -c 'sudo -H -S -n  -u root /bin/sh -c '"'"'echo BECOME-SUCCESS-drtflzxccylmtnutbwvljdzcmelhsrfz ; /opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754020322.865476-2771-196276231975880/AnsiballZ_cron.py'"'"' && sleep 0'
2025-08-01T03:52:03.1587654Z <127.0.0.1> EXEC /bin/sh -c 'rm -f -r /home/runner/.ansible/tmp/ansible-tmp-1754020322.865476-2771-196276231975880/ > /dev/null 2>&1 && sleep 0'
2025-08-01T03:52:03.1588170Z changed: [localhost] => {
2025-08-01T03:52:03.1588365Z     "changed": true,
2025-08-01T03:52:03.1588540Z     "envs": [],
2025-08-01T03:52:03.1588697Z     "invocation": {
2025-08-01T03:52:03.1588871Z         "module_args": {
2025-08-01T03:52:03.1589056Z             "backup": false,
2025-08-01T03:52:03.1589256Z             "cron_file": null,
2025-08-01T03:52:03.1589447Z             "day": "*",
2025-08-01T03:52:03.1589632Z             "disabled": false,
2025-08-01T03:52:03.1590098Z             "env": false,
2025-08-01T03:52:03.1590298Z             "hour": "0",
2025-08-01T03:52:03.1590504Z             "insertafter": null,
2025-08-01T03:52:03.1590714Z             "insertbefore": null,
2025-08-01T03:52:03.1590965Z             "job": "/usr/bin/date >> /tmp/date_log2.txt",
2025-08-01T03:52:03.1591215Z             "minute": "*",
2025-08-01T03:52:03.1591407Z             "month": "*",
2025-08-01T03:52:03.1591613Z             "name": "Log current date every minute",
2025-08-01T03:52:03.1591866Z             "special_time": null,
2025-08-01T03:52:03.1592070Z             "state": "absent",
2025-08-01T03:52:03.1592293Z             "user": "root",
2025-08-01T03:52:03.1592486Z             "weekday": "*"
2025-08-01T03:52:03.1592661Z         }
2025-08-01T03:52:03.1592808Z     },
2025-08-01T03:52:03.1592953Z     "jobs": []
2025-08-01T03:52:03.1593113Z }
2025-08-01T03:52:03.1593511Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:52:03.1594201Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:52:03.1594801Z Read vars_file 'vars.yaml'
2025-08-01T03:52:03.1594938Z 
2025-08-01T03:52:03.1595118Z TASK [Post Deployment Verification] ********************************************
2025-08-01T03:52:03.1595710Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:147
2025-08-01T03:52:03.3386404Z <127.0.0.1> ESTABLISH LOCAL CONNECTION FOR USER: runner
2025-08-01T03:52:03.3386989Z <127.0.0.1> EXEC /bin/sh -c 'echo ~runner && sleep 0'
2025-08-01T03:52:03.3388691Z <127.0.0.1> EXEC /bin/sh -c '( umask 77 && mkdir -p "` echo /home/runner/.ansible/tmp `"&& mkdir "` echo /home/runner/.ansible/tmp/ansible-tmp-1754020323.1670437-2802-28104539389649 `" && echo ansible-tmp-1754020323.1670437-2802-28104539389649="` echo /home/runner/.ansible/tmp/ansible-tmp-1754020323.1670437-2802-28104539389649 `" ) && sleep 0'
2025-08-01T03:52:03.3390769Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/command.py
2025-08-01T03:52:03.3391732Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-258493hsxbe1/tmplpon6l35 TO /home/runner/.ansible/tmp/ansible-tmp-1754020323.1670437-2802-28104539389649/AnsiballZ_command.py
2025-08-01T03:52:03.3392985Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754020323.1670437-2802-28104539389649/ /home/runner/.ansible/tmp/ansible-tmp-1754020323.1670437-2802-28104539389649/AnsiballZ_command.py && sleep 0'
2025-08-01T03:52:03.3394537Z <127.0.0.1> EXEC /bin/sh -c 'sudo -H -S -n  -u root /bin/sh -c '"'"'echo BECOME-SUCCESS-htwhszwmzvrbuqjnqaiwexocqwwczako ; /opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754020323.1670437-2802-28104539389649/AnsiballZ_command.py'"'"' && sleep 0'
2025-08-01T03:52:03.3395781Z <127.0.0.1> EXEC /bin/sh -c 'rm -f -r /home/runner/.ansible/tmp/ansible-tmp-1754020323.1670437-2802-28104539389649/ > /dev/null 2>&1 && sleep 0'
2025-08-01T03:52:03.3396281Z changed: [localhost] => {
2025-08-01T03:52:03.3396496Z     "changed": true,
2025-08-01T03:52:03.3396661Z     "cmd": [
2025-08-01T03:52:03.3396815Z         "crontab",
2025-08-01T03:52:03.3396973Z         "-l"
2025-08-01T03:52:03.3397121Z     ],
2025-08-01T03:52:03.3397272Z     "delta": "0:00:00.002911",
2025-08-01T03:52:03.3397481Z     "end": "2025-08-01 03:52:03.317007",
2025-08-01T03:52:03.3397702Z     "invocation": {
2025-08-01T03:52:03.3397872Z         "module_args": {
2025-08-01T03:52:03.3398073Z             "_raw_params": "crontab -l",
2025-08-01T03:52:03.3398298Z             "_uses_shell": false,
2025-08-01T03:52:03.3398505Z             "argv": null,
2025-08-01T03:52:03.3398696Z             "chdir": null,
2025-08-01T03:52:03.3398882Z             "creates": null,
2025-08-01T03:52:03.3399084Z             "executable": null,
2025-08-01T03:52:03.3399305Z             "expand_argument_vars": true,
2025-08-01T03:52:03.3399527Z             "removes": null,
2025-08-01T03:52:03.3399722Z             "stdin": null,
2025-08-01T03:52:03.3400091Z             "stdin_add_newline": true,
2025-08-01T03:52:03.3400323Z             "strip_empty_ends": true
2025-08-01T03:52:03.3400524Z         }
2025-08-01T03:52:03.3400669Z     },
2025-08-01T03:52:03.3400806Z     "msg": "",
2025-08-01T03:52:03.3400960Z     "rc": 0,
2025-08-01T03:52:03.3401119Z     "start": "2025-08-01 03:52:03.314096",
2025-08-01T03:52:03.3401335Z     "stderr": "",
2025-08-01T03:52:03.3401511Z     "stderr_lines": [],
2025-08-01T03:52:03.3401688Z     "stdout": "",
2025-08-01T03:52:03.3401859Z     "stdout_lines": []
2025-08-01T03:52:03.3402026Z }
2025-08-01T03:52:03.3402437Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:52:03.3403118Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:52:03.3403568Z Read vars_file 'vars.yaml'
2025-08-01T03:52:03.3403700Z 
2025-08-01T03:52:03.3403898Z TASK [Save crontab output to file (even if empty) for after rollback] **********
2025-08-01T03:52:03.3404647Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:174
2025-08-01T03:52:03.6750744Z <127.0.0.1> ESTABLISH LOCAL CONNECTION FOR USER: runner
2025-08-01T03:52:03.6751374Z <127.0.0.1> EXEC /bin/sh -c 'echo ~runner && sleep 0'
2025-08-01T03:52:03.6753334Z <127.0.0.1> EXEC /bin/sh -c '( umask 77 && mkdir -p "` echo /home/runner/.ansible/tmp `"&& mkdir "` echo /home/runner/.ansible/tmp/ansible-tmp-1754020323.3556342-2830-195973515389506 `" && echo ansible-tmp-1754020323.3556342-2830-195973515389506="` echo /home/runner/.ansible/tmp/ansible-tmp-1754020323.3556342-2830-195973515389506 `" ) && sleep 0'
2025-08-01T03:52:03.6755596Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/stat.py
2025-08-01T03:52:03.6757364Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-258493hsxbe1/tmpbltvecn6 TO /home/runner/.ansible/tmp/ansible-tmp-1754020323.3556342-2830-195973515389506/AnsiballZ_stat.py
2025-08-01T03:52:03.6759513Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754020323.3556342-2830-195973515389506/ /home/runner/.ansible/tmp/ansible-tmp-1754020323.3556342-2830-195973515389506/AnsiballZ_stat.py && sleep 0'
2025-08-01T03:52:03.6762352Z <127.0.0.1> EXEC /bin/sh -c 'sudo -H -S -n  -u root /bin/sh -c '"'"'echo BECOME-SUCCESS-uwatlcosjnymgujxkbzutnvufdpzvsiv ; /opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754020323.3556342-2830-195973515389506/AnsiballZ_stat.py'"'"' && sleep 0'
2025-08-01T03:52:03.6764793Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-258493hsxbe1/.kujjl8a5 TO /home/runner/.ansible/tmp/ansible-tmp-1754020323.3556342-2830-195973515389506/.source.txt
2025-08-01T03:52:03.6766839Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754020323.3556342-2830-195973515389506/ /home/runner/.ansible/tmp/ansible-tmp-1754020323.3556342-2830-195973515389506/.source.txt && sleep 0'
2025-08-01T03:52:03.6768075Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/copy.py
2025-08-01T03:52:03.6768980Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-258493hsxbe1/tmpctx_tkub TO /home/runner/.ansible/tmp/ansible-tmp-1754020323.3556342-2830-195973515389506/AnsiballZ_copy.py
2025-08-01T03:52:03.6770423Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754020323.3556342-2830-195973515389506/ /home/runner/.ansible/tmp/ansible-tmp-1754020323.3556342-2830-195973515389506/AnsiballZ_copy.py && sleep 0'
2025-08-01T03:52:03.6771968Z <127.0.0.1> EXEC /bin/sh -c 'sudo -H -S -n  -u root /bin/sh -c '"'"'echo BECOME-SUCCESS-vhmlmclkcipckwsxqjjvenxytaitmzvg ; /opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754020323.3556342-2830-195973515389506/AnsiballZ_copy.py'"'"' && sleep 0'
2025-08-01T03:52:03.6773208Z <127.0.0.1> EXEC /bin/sh -c 'rm -f -r /home/runner/.ansible/tmp/ansible-tmp-1754020323.3556342-2830-195973515389506/ > /dev/null 2>&1 && sleep 0'
2025-08-01T03:52:03.6773720Z changed: [localhost] => {
2025-08-01T03:52:03.6773926Z     "changed": true,
2025-08-01T03:52:03.6774164Z     "checksum": "3dbd06bbf60d27d2f41a22bbac038156fa5cb110",
2025-08-01T03:52:03.6774553Z     "dest": "/tmp/CHG123456789/rollback_crontab_pkrvmjbmru5nbw0_after.txt",
2025-08-01T03:52:03.6774871Z     "diff": [],
2025-08-01T03:52:03.6775035Z     "gid": 0,
2025-08-01T03:52:03.6775204Z     "group": "root",
2025-08-01T03:52:03.6775377Z     "invocation": {
2025-08-01T03:52:03.6775554Z         "module_args": {
2025-08-01T03:52:03.6775762Z             "_original_basename": ".kujjl8a5",
2025-08-01T03:52:03.6776009Z             "attributes": null,
2025-08-01T03:52:03.6776213Z             "backup": false,
2025-08-01T03:52:03.6776473Z             "checksum": "3dbd06bbf60d27d2f41a22bbac038156fa5cb110",
2025-08-01T03:52:03.6776744Z             "content": null,
2025-08-01T03:52:03.6777237Z             "dest": "/tmp/CHG123456789/rollback_crontab_pkrvmjbmru5nbw0_after.txt",
2025-08-01T03:52:03.6777599Z             "directory_mode": null,
2025-08-01T03:52:03.6777995Z             "follow": false,
2025-08-01T03:52:03.6778225Z             "force": true,
2025-08-01T03:52:03.6778408Z             "group": null,
2025-08-01T03:52:03.6778601Z             "local_follow": null,
2025-08-01T03:52:03.6778805Z             "mode": "0644",
2025-08-01T03:52:03.6778993Z             "owner": null,
2025-08-01T03:52:03.6779173Z             "remote_src": null,
2025-08-01T03:52:03.6779370Z             "selevel": null,
2025-08-01T03:52:03.6779555Z             "serole": null,
2025-08-01T03:52:03.6780376Z             "setype": null,
2025-08-01T03:52:03.6780616Z             "seuser": null,
2025-08-01T03:52:03.6781153Z             "src": "/home/runner/.ansible/tmp/ansible-tmp-1754020323.3556342-2830-195973515389506/.source.txt",
2025-08-01T03:52:03.6781579Z             "unsafe_writes": false,
2025-08-01T03:52:03.6781789Z             "validate": null
2025-08-01T03:52:03.6781974Z         }
2025-08-01T03:52:03.6782120Z     },
2025-08-01T03:52:03.6782309Z     "md5sum": "33ed9984dc822d8dfe3f69e19613cdab",
2025-08-01T03:52:03.6782547Z     "mode": "0644",
2025-08-01T03:52:03.6782720Z     "owner": "root",
2025-08-01T03:52:03.6782886Z     "size": 28,
2025-08-01T03:52:03.6783242Z     "src": "/home/runner/.ansible/tmp/ansible-tmp-1754020323.3556342-2830-195973515389506/.source.txt",
2025-08-01T03:52:03.6783635Z     "state": "file",
2025-08-01T03:52:03.6783794Z     "uid": 0
2025-08-01T03:52:03.6783950Z }
2025-08-01T03:52:03.6784349Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:52:03.6785056Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:52:03.6785507Z Read vars_file 'vars.yaml'
2025-08-01T03:52:03.6785645Z 
2025-08-01T03:52:03.6785846Z TASK [Failure message if saving crontab failed for after rollback file] ********
2025-08-01T03:52:03.6786427Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:183
2025-08-01T03:52:03.6834771Z skipping: [localhost] => {
2025-08-01T03:52:03.6835283Z     "changed": false,
2025-08-01T03:52:03.6835692Z     "false_condition": "rollback_after_stat.stat.exists",
2025-08-01T03:52:03.6836180Z     "skip_reason": "Conditional result was False"
2025-08-01T03:52:03.6836590Z }
2025-08-01T03:52:03.6836725Z 
2025-08-01T03:52:03.6836915Z PLAY RECAP *********************************************************************
2025-08-01T03:52:03.6837576Z localhost                  : ok=10   changed=6    unreachable=0    failed=0    skipped=3    rescued=0    ignored=0   
2025-08-01T03:52:03.6838082Z 
2025-08-01T03:52:03.7277863Z ##[group]Run ansible-playbook -vvvvv cronjob_jobs.yaml --tags rollback
2025-08-01T03:52:03.7278377Z [36;1mansible-playbook -vvvvv cronjob_jobs.yaml --tags rollback[0m
2025-08-01T03:52:03.7306991Z shell: /usr/bin/bash -e {0}
2025-08-01T03:52:03.7307210Z env:
2025-08-01T03:52:03.7307447Z   pythonLocation: /opt/hostedtoolcache/Python/3.10.18/x64
2025-08-01T03:52:03.7307813Z   LD_LIBRARY_PATH: /opt/hostedtoolcache/Python/3.10.18/x64/lib
2025-08-01T03:52:03.7308100Z ##[endgroup]
2025-08-01T03:52:04.0809354Z [WARNING]: No inventory was parsed, only implicit localhost is available
2025-08-01T03:52:04.0836263Z [WARNING]: provided hosts list is empty, only localhost is available. Note that
2025-08-01T03:52:04.0837001Z the implicit localhost does not match 'all'
2025-08-01T03:52:04.1654265Z ansible-playbook [core 2.17.13]
2025-08-01T03:52:04.1654710Z   config file = None
2025-08-01T03:52:04.1655498Z   configured module search path = ['/home/runner/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
2025-08-01T03:52:04.1656663Z   ansible python module location = /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible
2025-08-01T03:52:04.1657694Z   ansible collection location = /home/runner/.ansible/collections:/usr/share/ansible/collections
2025-08-01T03:52:04.1658553Z   executable location = /opt/hostedtoolcache/Python/3.10.18/x64/bin/ansible-playbook
2025-08-01T03:52:04.1659135Z   python version = 3.10.18 (main, Jun  4 2025, 04:04:42) [GCC 13.3.0] (/opt/hostedtoolcache/Python/3.10.18/x64/bin/python)
2025-08-01T03:52:04.1659588Z   jinja version = 3.1.6
2025-08-01T03:52:04.1660020Z   libyaml = True
2025-08-01T03:52:04.1660248Z No config file found; using defaults
2025-08-01T03:52:04.1660512Z setting up inventory plugins
2025-08-01T03:52:04.1660764Z Loading collection ansible.builtin from 
2025-08-01T03:52:04.1661189Z host_list declined parsing /etc/ansible/hosts as it did not pass its verify_file() method
2025-08-01T03:52:04.1661751Z Skipping due to inventory source not existing or not being readable by the current user
2025-08-01T03:52:04.1662309Z script declined parsing /etc/ansible/hosts as it did not pass its verify_file() method
2025-08-01T03:52:04.1662845Z auto declined parsing /etc/ansible/hosts as it did not pass its verify_file() method
2025-08-01T03:52:04.1663392Z Skipping due to inventory source not existing or not being readable by the current user
2025-08-01T03:52:04.1663935Z yaml declined parsing /etc/ansible/hosts as it did not pass its verify_file() method
2025-08-01T03:52:04.1664459Z Skipping due to inventory source not existing or not being readable by the current user
2025-08-01T03:52:04.1664990Z ini declined parsing /etc/ansible/hosts as it did not pass its verify_file() method
2025-08-01T03:52:04.1665513Z Skipping due to inventory source not existing or not being readable by the current user
2025-08-01T03:52:04.1666047Z toml declined parsing /etc/ansible/hosts as it did not pass its verify_file() method
2025-08-01T03:52:04.1666853Z Loading callback plugin default of type stdout, v2.0 from /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/plugins/callback/default.py
2025-08-01T03:52:04.1667524Z Attempting to use 'default' callback.
2025-08-01T03:52:04.1667873Z Skipping callback 'default', as we already have a stdout callback.
2025-08-01T03:52:04.1668216Z Attempting to use 'junit' callback.
2025-08-01T03:52:04.1668471Z Attempting to use 'minimal' callback.
2025-08-01T03:52:04.1668795Z Skipping callback 'minimal', as we already have a stdout callback.
2025-08-01T03:52:04.1669134Z Attempting to use 'oneline' callback.
2025-08-01T03:52:04.1669463Z Skipping callback 'oneline', as we already have a stdout callback.
2025-08-01T03:52:04.1669914Z Attempting to use 'tree' callback.
2025-08-01T03:52:04.1670187Z 
2025-08-01T03:52:04.1670370Z PLAYBOOK: cronjob_jobs.yaml ****************************************************
2025-08-01T03:52:04.1670722Z Positional arguments: cronjob_jobs.yaml
2025-08-01T03:52:04.1670976Z verbosity: 5
2025-08-01T03:52:04.1671360Z connection: ssh
2025-08-01T03:52:04.1671555Z become_method: sudo
2025-08-01T03:52:04.1671740Z tags: ('rollback',)
2025-08-01T03:52:04.1671942Z inventory: ('/etc/ansible/hosts',)
2025-08-01T03:52:04.1672183Z forks: 5
2025-08-01T03:52:04.1672359Z 1 plays in cronjob_jobs.yaml
2025-08-01T03:52:04.1672851Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:52:04.1673532Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:52:04.1673981Z Read vars_file 'vars.yaml'
2025-08-01T03:52:04.1674406Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:52:04.1675081Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:52:04.1675524Z Read vars_file 'vars.yaml'
2025-08-01T03:52:04.1675950Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:52:04.1676612Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:52:04.1677174Z Read vars_file 'vars.yaml'
2025-08-01T03:52:04.1677306Z 
2025-08-01T03:52:04.1677470Z PLAY [deployment of cronjobs] **************************************************
2025-08-01T03:52:04.1678014Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:52:04.1678675Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:52:04.1679112Z Read vars_file 'vars.yaml'
2025-08-01T03:52:04.1679235Z 
2025-08-01T03:52:04.1679395Z TASK [Check if directory exists] ***********************************************
2025-08-01T03:52:04.1680055Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:10
2025-08-01T03:52:04.4381527Z <127.0.0.1> ESTABLISH LOCAL CONNECTION FOR USER: runner
2025-08-01T03:52:04.4382115Z <127.0.0.1> EXEC /bin/sh -c 'echo ~runner && sleep 0'
2025-08-01T03:52:04.4384031Z <127.0.0.1> EXEC /bin/sh -c '( umask 77 && mkdir -p "` echo /home/runner/.ansible/tmp `"&& mkdir "` echo /home/runner/.ansible/tmp/ansible-tmp-1754020324.1865659-2876-269245131718252 `" && echo ansible-tmp-1754020324.1865659-2876-269245131718252="` echo /home/runner/.ansible/tmp/ansible-tmp-1754020324.1865659-2876-269245131718252 `" ) && sleep 0'
2025-08-01T03:52:04.4386019Z Including module_utils file ansible/__init__.py
2025-08-01T03:52:04.4386569Z Including module_utils file ansible/module_utils/__init__.py
2025-08-01T03:52:04.4387172Z Including module_utils file ansible/module_utils/basic.py
2025-08-01T03:52:04.4387782Z Including module_utils file ansible/module_utils/_text.py
2025-08-01T03:52:04.4388402Z Including module_utils file ansible/module_utils/common/_utils.py
2025-08-01T03:52:04.4389085Z Including module_utils file ansible/module_utils/common/__init__.py
2025-08-01T03:52:04.4390136Z Including module_utils file ansible/module_utils/common/arg_spec.py
2025-08-01T03:52:04.4390859Z Including module_utils file ansible/module_utils/common/file.py
2025-08-01T03:52:04.4391543Z Including module_utils file ansible/module_utils/common/locale.py
2025-08-01T03:52:04.4392267Z Including module_utils file ansible/module_utils/common/parameters.py
2025-08-01T03:52:04.4393011Z Including module_utils file ansible/module_utils/common/collections.py
2025-08-01T03:52:04.4393728Z Including module_utils file ansible/module_utils/common/process.py
2025-08-01T03:52:04.4394431Z Including module_utils file ansible/module_utils/common/sys_info.py
2025-08-01T03:52:04.4395160Z Including module_utils file ansible/module_utils/common/text/converters.py
2025-08-01T03:52:04.4395939Z Including module_utils file ansible/module_utils/common/text/__init__.py
2025-08-01T03:52:04.4396976Z Including module_utils file ansible/module_utils/common/text/formatters.py
2025-08-01T03:52:04.4397776Z Including module_utils file ansible/module_utils/common/validation.py
2025-08-01T03:52:04.4398511Z Including module_utils file ansible/module_utils/common/warnings.py
2025-08-01T03:52:04.4398957Z Including module_utils file ansible/module_utils/compat/selinux.py
2025-08-01T03:52:04.4399394Z Including module_utils file ansible/module_utils/compat/__init__.py
2025-08-01T03:52:04.4400003Z Including module_utils file ansible/module_utils/distro/__init__.py
2025-08-01T03:52:04.4400409Z Including module_utils file ansible/module_utils/distro/_distro.py
2025-08-01T03:52:04.4400792Z Including module_utils file ansible/module_utils/errors.py
2025-08-01T03:52:04.4401188Z Including module_utils file ansible/module_utils/parsing/convert_bool.py
2025-08-01T03:52:04.4401618Z Including module_utils file ansible/module_utils/parsing/__init__.py
2025-08-01T03:52:04.4402011Z Including module_utils file ansible/module_utils/pycompat24.py
2025-08-01T03:52:04.4402406Z Including module_utils file ansible/module_utils/six/__init__.py
2025-08-01T03:52:04.4402946Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/stat.py
2025-08-01T03:52:04.4404027Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-28736uyt2c5x/tmp618j_y8t TO /home/runner/.ansible/tmp/ansible-tmp-1754020324.1865659-2876-269245131718252/AnsiballZ_stat.py
2025-08-01T03:52:04.4405264Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754020324.1865659-2876-269245131718252/ /home/runner/.ansible/tmp/ansible-tmp-1754020324.1865659-2876-269245131718252/AnsiballZ_stat.py && sleep 0'
2025-08-01T03:52:04.4406807Z <127.0.0.1> EXEC /bin/sh -c 'sudo -H -S -n  -u root /bin/sh -c '"'"'echo BECOME-SUCCESS-doljdnhruoxxwpiyyulsobvbnhqwspoi ; /opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754020324.1865659-2876-269245131718252/AnsiballZ_stat.py'"'"' && sleep 0'
2025-08-01T03:52:04.4408059Z <127.0.0.1> EXEC /bin/sh -c 'rm -f -r /home/runner/.ansible/tmp/ansible-tmp-1754020324.1865659-2876-269245131718252/ > /dev/null 2>&1 && sleep 0'
2025-08-01T03:52:04.4408569Z ok: [localhost] => {
2025-08-01T03:52:04.4408755Z     "changed": false,
2025-08-01T03:52:04.4409064Z     "invocation": {
2025-08-01T03:52:04.4409351Z         "module_args": {
2025-08-01T03:52:04.4409569Z             "checksum_algorithm": "sha1",
2025-08-01T03:52:04.4410116Z             "follow": false,
2025-08-01T03:52:04.4410344Z             "get_attributes": true,
2025-08-01T03:52:04.4410570Z             "get_checksum": true,
2025-08-01T03:52:04.4410782Z             "get_mime": true,
2025-08-01T03:52:04.4410999Z             "path": "/tmp/CHG123456789"
2025-08-01T03:52:04.4411218Z         }
2025-08-01T03:52:04.4411369Z     },
2025-08-01T03:52:04.4411517Z     "stat": {
2025-08-01T03:52:04.4411714Z         "atime": 1754020316.6043227,
2025-08-01T03:52:04.4411937Z         "attr_flags": "e",
2025-08-01T03:52:04.4412136Z         "attributes": [
2025-08-01T03:52:04.4412326Z             "extents"
2025-08-01T03:52:04.4412497Z         ],
2025-08-01T03:52:04.4412654Z         "block_size": 4096,
2025-08-01T03:52:04.4412850Z         "blocks": 8,
2025-08-01T03:52:04.4413028Z         "charset": "binary",
2025-08-01T03:52:04.4413236Z         "ctime": 1754020323.654344,
2025-08-01T03:52:04.4413447Z         "dev": 2049,
2025-08-01T03:52:04.4413624Z         "device_type": 0,
2025-08-01T03:52:04.4413824Z         "executable": true,
2025-08-01T03:52:04.4414016Z         "exists": true,
2025-08-01T03:52:04.4414189Z         "gid": 0,
2025-08-01T03:52:04.4414354Z         "gr_name": "root",
2025-08-01T03:52:04.4414546Z         "inode": 801305,
2025-08-01T03:52:04.4414726Z         "isblk": false,
2025-08-01T03:52:04.4414902Z         "ischr": false,
2025-08-01T03:52:04.4415070Z         "isdir": true,
2025-08-01T03:52:04.4415257Z         "isfifo": false,
2025-08-01T03:52:04.4415437Z         "isgid": false,
2025-08-01T03:52:04.4415604Z         "islnk": false,
2025-08-01T03:52:04.4415920Z         "isreg": false,
2025-08-01T03:52:04.4416108Z         "issock": false,
2025-08-01T03:52:04.4416290Z         "isuid": false,
2025-08-01T03:52:04.4416479Z         "mimetype": "inode/directory",
2025-08-01T03:52:04.4416710Z         "mode": "0755",
2025-08-01T03:52:04.4416886Z         "mtime": 1754020323.654344,
2025-08-01T03:52:04.4417089Z         "nlink": 2,
2025-08-01T03:52:04.4417265Z         "path": "/tmp/CHG123456789",
2025-08-01T03:52:04.4417484Z         "pw_name": "root",
2025-08-01T03:52:04.4417685Z         "readable": true,
2025-08-01T03:52:04.4417868Z         "rgrp": true,
2025-08-01T03:52:04.4418044Z         "roth": true,
2025-08-01T03:52:04.4418211Z         "rusr": true,
2025-08-01T03:52:04.4418381Z         "size": 4096,
2025-08-01T03:52:04.4418547Z         "uid": 0,
2025-08-01T03:52:04.4418722Z         "version": "1835074869",
2025-08-01T03:52:04.4418923Z         "wgrp": false,
2025-08-01T03:52:04.4419102Z         "woth": false,
2025-08-01T03:52:04.4419275Z         "writeable": true,
2025-08-01T03:52:04.4419470Z         "wusr": true,
2025-08-01T03:52:04.4419643Z         "xgrp": true,
2025-08-01T03:52:04.4420063Z         "xoth": true,
2025-08-01T03:52:04.4420378Z         "xusr": true
2025-08-01T03:52:04.4420701Z     }
2025-08-01T03:52:04.4420855Z }
2025-08-01T03:52:04.4421260Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:52:04.4421951Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:52:04.4422395Z Read vars_file 'vars.yaml'
2025-08-01T03:52:04.4422533Z 
2025-08-01T03:52:04.4422709Z TASK [Show result if directory exists] *****************************************
2025-08-01T03:52:04.4423258Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:18
2025-08-01T03:52:04.4689981Z ok: [localhost] => {
2025-08-01T03:52:04.4690437Z     "msg": "Directory exists at /tmp/CHG123456789"
2025-08-01T03:52:04.4690881Z }
2025-08-01T03:52:04.4691542Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:52:04.4692727Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:52:04.4693493Z Read vars_file 'vars.yaml'
2025-08-01T03:52:04.4693714Z 
2025-08-01T03:52:04.4694016Z TASK [Ensure to create "/tmp/CHG123456789" directory"] *************************
2025-08-01T03:52:04.4694931Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:26
2025-08-01T03:52:04.4808298Z skipping: [localhost] => {
2025-08-01T03:52:04.4808719Z     "changed": false,
2025-08-01T03:52:04.4809107Z     "false_condition": "not dir_stat.stat.exists",
2025-08-01T03:52:04.4809621Z     "skip_reason": "Conditional result was False"
2025-08-01T03:52:04.4810194Z }
2025-08-01T03:52:04.4810927Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:52:04.4812123Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:52:04.4812911Z Read vars_file 'vars.yaml'
2025-08-01T03:52:04.4813146Z 
2025-08-01T03:52:04.4813388Z TASK [Get the hostname] ********************************************************
2025-08-01T03:52:04.4814272Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:36
2025-08-01T03:52:04.7601760Z <127.0.0.1> ESTABLISH LOCAL CONNECTION FOR USER: runner
2025-08-01T03:52:04.7602367Z <127.0.0.1> EXEC /bin/sh -c 'echo ~runner && sleep 0'
2025-08-01T03:52:04.7604494Z <127.0.0.1> EXEC /bin/sh -c '( umask 77 && mkdir -p "` echo /home/runner/.ansible/tmp `"&& mkdir "` echo /home/runner/.ansible/tmp/ansible-tmp-1754020324.4931052-2907-260625560613022 `" && echo ansible-tmp-1754020324.4931052-2907-260625560613022="` echo /home/runner/.ansible/tmp/ansible-tmp-1754020324.4931052-2907-260625560613022 `" ) && sleep 0'
2025-08-01T03:52:04.7606406Z Including module_utils file ansible/__init__.py
2025-08-01T03:52:04.7606956Z Including module_utils file ansible/module_utils/__init__.py
2025-08-01T03:52:04.7607553Z Including module_utils file ansible/module_utils/basic.py
2025-08-01T03:52:04.7608119Z Including module_utils file ansible/module_utils/_text.py
2025-08-01T03:52:04.7608737Z Including module_utils file ansible/module_utils/common/_utils.py
2025-08-01T03:52:04.7609389Z Including module_utils file ansible/module_utils/common/__init__.py
2025-08-01T03:52:04.7610249Z Including module_utils file ansible/module_utils/common/arg_spec.py
2025-08-01T03:52:04.7610941Z Including module_utils file ansible/module_utils/common/collections.py
2025-08-01T03:52:04.7611619Z Including module_utils file ansible/module_utils/common/file.py
2025-08-01T03:52:04.7612275Z Including module_utils file ansible/module_utils/common/locale.py
2025-08-01T03:52:04.7612968Z Including module_utils file ansible/module_utils/common/parameters.py
2025-08-01T03:52:04.7613703Z Including module_utils file ansible/module_utils/common/process.py
2025-08-01T03:52:04.7614454Z Including module_utils file ansible/module_utils/common/sys_info.py
2025-08-01T03:52:04.7615430Z Including module_utils file ansible/module_utils/common/text/converters.py
2025-08-01T03:52:04.7616201Z Including module_utils file ansible/module_utils/common/text/__init__.py
2025-08-01T03:52:04.7616956Z Including module_utils file ansible/module_utils/common/text/formatters.py
2025-08-01T03:52:04.7617706Z Including module_utils file ansible/module_utils/common/validation.py
2025-08-01T03:52:04.7618418Z Including module_utils file ansible/module_utils/common/warnings.py
2025-08-01T03:52:04.7619125Z Including module_utils file ansible/module_utils/compat/selinux.py
2025-08-01T03:52:04.7619996Z Including module_utils file ansible/module_utils/compat/__init__.py
2025-08-01T03:52:04.7620569Z Including module_utils file ansible/module_utils/distro/__init__.py
2025-08-01T03:52:04.7620975Z Including module_utils file ansible/module_utils/distro/_distro.py
2025-08-01T03:52:04.7621352Z Including module_utils file ansible/module_utils/errors.py
2025-08-01T03:52:04.7621766Z Including module_utils file ansible/module_utils/parsing/convert_bool.py
2025-08-01T03:52:04.7622199Z Including module_utils file ansible/module_utils/parsing/__init__.py
2025-08-01T03:52:04.7622612Z Including module_utils file ansible/module_utils/pycompat24.py
2025-08-01T03:52:04.7622999Z Including module_utils file ansible/module_utils/six/__init__.py
2025-08-01T03:52:04.7623553Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/command.py
2025-08-01T03:52:04.7624486Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-28736uyt2c5x/tmpgj8yyc_k TO /home/runner/.ansible/tmp/ansible-tmp-1754020324.4931052-2907-260625560613022/AnsiballZ_command.py
2025-08-01T03:52:04.7625760Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754020324.4931052-2907-260625560613022/ /home/runner/.ansible/tmp/ansible-tmp-1754020324.4931052-2907-260625560613022/AnsiballZ_command.py && sleep 0'
2025-08-01T03:52:04.7627344Z <127.0.0.1> EXEC /bin/sh -c 'sudo -H -S -n  -u root /bin/sh -c '"'"'echo BECOME-SUCCESS-itjoszivazvvvlcisnrqovzzfdenfjdr ; /opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754020324.4931052-2907-260625560613022/AnsiballZ_command.py'"'"' && sleep 0'
2025-08-01T03:52:04.7628607Z <127.0.0.1> EXEC /bin/sh -c 'rm -f -r /home/runner/.ansible/tmp/ansible-tmp-1754020324.4931052-2907-260625560613022/ > /dev/null 2>&1 && sleep 0'
2025-08-01T03:52:04.7629115Z changed: [localhost] => {
2025-08-01T03:52:04.7629318Z     "changed": true,
2025-08-01T03:52:04.7629506Z     "cmd": "hostname",
2025-08-01T03:52:04.7629687Z     "delta": "0:00:00.002896",
2025-08-01T03:52:04.7630104Z     "end": "2025-08-01 03:52:04.737678",
2025-08-01T03:52:04.7630323Z     "invocation": {
2025-08-01T03:52:04.7630651Z         "module_args": {
2025-08-01T03:52:04.7630971Z             "_raw_params": "hostname",
2025-08-01T03:52:04.7631301Z             "_uses_shell": true,
2025-08-01T03:52:04.7631511Z             "argv": null,
2025-08-01T03:52:04.7631701Z             "chdir": null,
2025-08-01T03:52:04.7631903Z             "creates": null,
2025-08-01T03:52:04.7632108Z             "executable": null,
2025-08-01T03:52:04.7632329Z             "expand_argument_vars": true,
2025-08-01T03:52:04.7632562Z             "removes": null,
2025-08-01T03:52:04.7632759Z             "stdin": null,
2025-08-01T03:52:04.7632958Z             "stdin_add_newline": true,
2025-08-01T03:52:04.7633192Z             "strip_empty_ends": true
2025-08-01T03:52:04.7633399Z         }
2025-08-01T03:52:04.7633558Z     },
2025-08-01T03:52:04.7633702Z     "msg": "",
2025-08-01T03:52:04.7633865Z     "rc": 0,
2025-08-01T03:52:04.7634034Z     "start": "2025-08-01 03:52:04.734782",
2025-08-01T03:52:04.7634257Z     "stderr": "",
2025-08-01T03:52:04.7634439Z     "stderr_lines": [],
2025-08-01T03:52:04.7634642Z     "stdout": "pkrvmjbmru5nbw0",
2025-08-01T03:52:04.7634857Z     "stdout_lines": [
2025-08-01T03:52:04.7635038Z         "pkrvmjbmru5nbw0"
2025-08-01T03:52:04.7635225Z     ]
2025-08-01T03:52:04.7635501Z }
2025-08-01T03:52:04.7635910Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:52:04.7636588Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:52:04.7637037Z Read vars_file 'vars.yaml'
2025-08-01T03:52:04.7637170Z 
2025-08-01T03:52:04.7637357Z TASK [check existence of rollback before file] *********************************
2025-08-01T03:52:04.7637900Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:57
2025-08-01T03:52:04.9539502Z <127.0.0.1> ESTABLISH LOCAL CONNECTION FOR USER: runner
2025-08-01T03:52:04.9540268Z <127.0.0.1> EXEC /bin/sh -c 'echo ~runner && sleep 0'
2025-08-01T03:52:04.9541517Z <127.0.0.1> EXEC /bin/sh -c '( umask 77 && mkdir -p "` echo /home/runner/.ansible/tmp `"&& mkdir "` echo /home/runner/.ansible/tmp/ansible-tmp-1754020324.7761173-2936-221026466623901 `" && echo ansible-tmp-1754020324.7761173-2936-221026466623901="` echo /home/runner/.ansible/tmp/ansible-tmp-1754020324.7761173-2936-221026466623901 `" ) && sleep 0'
2025-08-01T03:52:04.9542871Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/stat.py
2025-08-01T03:52:04.9543770Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-28736uyt2c5x/tmp9ou3oc5u TO /home/runner/.ansible/tmp/ansible-tmp-1754020324.7761173-2936-221026466623901/AnsiballZ_stat.py
2025-08-01T03:52:04.9545003Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754020324.7761173-2936-221026466623901/ /home/runner/.ansible/tmp/ansible-tmp-1754020324.7761173-2936-221026466623901/AnsiballZ_stat.py && sleep 0'
2025-08-01T03:52:04.9546550Z <127.0.0.1> EXEC /bin/sh -c 'sudo -H -S -n  -u root /bin/sh -c '"'"'echo BECOME-SUCCESS-mmgvasgwfttegsbjryttjalkpbtcmsbw ; /opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754020324.7761173-2936-221026466623901/AnsiballZ_stat.py'"'"' && sleep 0'
2025-08-01T03:52:04.9547796Z <127.0.0.1> EXEC /bin/sh -c 'rm -f -r /home/runner/.ansible/tmp/ansible-tmp-1754020324.7761173-2936-221026466623901/ > /dev/null 2>&1 && sleep 0'
2025-08-01T03:52:04.9548301Z ok: [localhost] => {
2025-08-01T03:52:04.9548490Z     "changed": false,
2025-08-01T03:52:04.9548664Z     "invocation": {
2025-08-01T03:52:04.9548839Z         "module_args": {
2025-08-01T03:52:04.9549041Z             "checksum_algorithm": "sha1",
2025-08-01T03:52:04.9549279Z             "follow": false,
2025-08-01T03:52:04.9549478Z             "get_attributes": true,
2025-08-01T03:52:04.9549700Z             "get_checksum": true,
2025-08-01T03:52:04.9550091Z             "get_mime": true,
2025-08-01T03:52:04.9550614Z             "path": "/tmp/CHG123456789/rollback_crontab_pkrvmjbmru5nbw0_before.txt"
2025-08-01T03:52:04.9550942Z         }
2025-08-01T03:52:04.9551093Z     },
2025-08-01T03:52:04.9551241Z     "stat": {
2025-08-01T03:52:04.9551403Z         "atime": 1754020322.8093371,
2025-08-01T03:52:04.9551630Z         "attr_flags": "e",
2025-08-01T03:52:04.9551819Z         "attributes": [
2025-08-01T03:52:04.9551999Z             "extents"
2025-08-01T03:52:04.9552159Z         ],
2025-08-01T03:52:04.9552312Z         "block_size": 4096,
2025-08-01T03:52:04.9552499Z         "blocks": 8,
2025-08-01T03:52:04.9552680Z         "charset": "us-ascii",
2025-08-01T03:52:04.9552939Z         "checksum": "65dd1caa04915cb7355ca0df991d5b5f4903c857",
2025-08-01T03:52:04.9553256Z         "ctime": 1754020322.8093371,
2025-08-01T03:52:04.9553468Z         "dev": 2049,
2025-08-01T03:52:04.9553640Z         "device_type": 0,
2025-08-01T03:52:04.9553838Z         "executable": false,
2025-08-01T03:52:04.9554031Z         "exists": true,
2025-08-01T03:52:04.9554205Z         "gid": 0,
2025-08-01T03:52:04.9554378Z         "gr_name": "root",
2025-08-01T03:52:04.9554569Z         "inode": 801403,
2025-08-01T03:52:04.9554748Z         "isblk": false,
2025-08-01T03:52:04.9554920Z         "ischr": false,
2025-08-01T03:52:04.9555235Z         "isdir": false,
2025-08-01T03:52:04.9555403Z         "isfifo": false,
2025-08-01T03:52:04.9555585Z         "isgid": false,
2025-08-01T03:52:04.9555746Z         "islnk": false,
2025-08-01T03:52:04.9555916Z         "isreg": true,
2025-08-01T03:52:04.9556086Z         "issock": false,
2025-08-01T03:52:04.9556265Z         "isuid": false,
2025-08-01T03:52:04.9556444Z         "mimetype": "text/plain",
2025-08-01T03:52:04.9556653Z         "mode": "0644",
2025-08-01T03:52:04.9556827Z         "mtime": 1754020322.5633352,
2025-08-01T03:52:04.9557021Z         "nlink": 1,
2025-08-01T03:52:04.9557309Z         "path": "/tmp/CHG123456789/rollback_crontab_pkrvmjbmru5nbw0_before.txt",
2025-08-01T03:52:04.9557634Z         "pw_name": "root",
2025-08-01T03:52:04.9557850Z         "readable": true,
2025-08-01T03:52:04.9558041Z         "rgrp": true,
2025-08-01T03:52:04.9558208Z         "roth": true,
2025-08-01T03:52:04.9558377Z         "rusr": true,
2025-08-01T03:52:04.9558535Z         "size": 86,
2025-08-01T03:52:04.9558702Z         "uid": 0,
2025-08-01T03:52:04.9558868Z         "version": "3278833431",
2025-08-01T03:52:04.9559164Z         "wgrp": false,
2025-08-01T03:52:04.9559393Z         "woth": false,
2025-08-01T03:52:04.9559700Z         "writeable": true,
2025-08-01T03:52:04.9560353Z         "wusr": true,
2025-08-01T03:52:04.9560634Z         "xgrp": false,
2025-08-01T03:52:04.9560864Z         "xoth": false,
2025-08-01T03:52:04.9561184Z         "xusr": false
2025-08-01T03:52:04.9561407Z     }
2025-08-01T03:52:04.9561677Z }
2025-08-01T03:52:04.9610807Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:52:04.9611889Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:52:04.9612381Z Read vars_file 'vars.yaml'
2025-08-01T03:52:04.9612524Z 
2025-08-01T03:52:04.9612717Z TASK [check existence of rollback after file] **********************************
2025-08-01T03:52:04.9613290Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:64
2025-08-01T03:52:05.1493798Z <127.0.0.1> ESTABLISH LOCAL CONNECTION FOR USER: runner
2025-08-01T03:52:05.1494418Z <127.0.0.1> EXEC /bin/sh -c 'echo ~runner && sleep 0'
2025-08-01T03:52:05.1495774Z <127.0.0.1> EXEC /bin/sh -c '( umask 77 && mkdir -p "` echo /home/runner/.ansible/tmp `"&& mkdir "` echo /home/runner/.ansible/tmp/ansible-tmp-1754020324.9710338-2965-280261017541094 `" && echo ansible-tmp-1754020324.9710338-2965-280261017541094="` echo /home/runner/.ansible/tmp/ansible-tmp-1754020324.9710338-2965-280261017541094 `" ) && sleep 0'
2025-08-01T03:52:05.1497205Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/stat.py
2025-08-01T03:52:05.1498427Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-28736uyt2c5x/tmpghvapk4i TO /home/runner/.ansible/tmp/ansible-tmp-1754020324.9710338-2965-280261017541094/AnsiballZ_stat.py
2025-08-01T03:52:05.1500033Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754020324.9710338-2965-280261017541094/ /home/runner/.ansible/tmp/ansible-tmp-1754020324.9710338-2965-280261017541094/AnsiballZ_stat.py && sleep 0'
2025-08-01T03:52:05.1501693Z <127.0.0.1> EXEC /bin/sh -c 'sudo -H -S -n  -u root /bin/sh -c '"'"'echo BECOME-SUCCESS-bjmseqzwphvabgraykpgjrcjtndcbpje ; /opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754020324.9710338-2965-280261017541094/AnsiballZ_stat.py'"'"' && sleep 0'
2025-08-01T03:52:05.1503021Z <127.0.0.1> EXEC /bin/sh -c 'rm -f -r /home/runner/.ansible/tmp/ansible-tmp-1754020324.9710338-2965-280261017541094/ > /dev/null 2>&1 && sleep 0'
2025-08-01T03:52:05.1503556Z ok: [localhost] => {
2025-08-01T03:52:05.1503771Z     "changed": false,
2025-08-01T03:52:05.1503958Z     "invocation": {
2025-08-01T03:52:05.1504152Z         "module_args": {
2025-08-01T03:52:05.1504367Z             "checksum_algorithm": "sha1",
2025-08-01T03:52:05.1504826Z             "follow": false,
2025-08-01T03:52:05.1505054Z             "get_attributes": true,
2025-08-01T03:52:05.1505288Z             "get_checksum": true,
2025-08-01T03:52:05.1505517Z             "get_mime": true,
2025-08-01T03:52:05.1505839Z             "path": "/tmp/CHG123456789/rollback_crontab_pkrvmjbmru5nbw0_after.txt"
2025-08-01T03:52:05.1506185Z         }
2025-08-01T03:52:05.1506341Z     },
2025-08-01T03:52:05.1506504Z     "stat": {
2025-08-01T03:52:05.1506676Z         "atime": 1754020323.653344,
2025-08-01T03:52:05.1506905Z         "attr_flags": "e",
2025-08-01T03:52:05.1507107Z         "attributes": [
2025-08-01T03:52:05.1507304Z             "extents"
2025-08-01T03:52:05.1507485Z         ],
2025-08-01T03:52:05.1507648Z         "block_size": 4096,
2025-08-01T03:52:05.1507859Z         "blocks": 8,
2025-08-01T03:52:05.1508047Z         "charset": "us-ascii",
2025-08-01T03:52:05.1508325Z         "checksum": "3dbd06bbf60d27d2f41a22bbac038156fa5cb110",
2025-08-01T03:52:05.1508628Z         "ctime": 1754020323.654344,
2025-08-01T03:52:05.1508851Z         "dev": 2049,
2025-08-01T03:52:05.1509032Z         "device_type": 0,
2025-08-01T03:52:05.1509240Z         "executable": false,
2025-08-01T03:52:05.1509449Z         "exists": true,
2025-08-01T03:52:05.1509631Z         "gid": 0,
2025-08-01T03:52:05.1509933Z         "gr_name": "root",
2025-08-01T03:52:05.1510126Z         "inode": 801418,
2025-08-01T03:52:05.1510320Z         "isblk": false,
2025-08-01T03:52:05.1510510Z         "ischr": false,
2025-08-01T03:52:05.1510695Z         "isdir": false,
2025-08-01T03:52:05.1510879Z         "isfifo": false,
2025-08-01T03:52:05.1511072Z         "isgid": false,
2025-08-01T03:52:05.1511238Z         "islnk": false,
2025-08-01T03:52:05.1511413Z         "isreg": true,
2025-08-01T03:52:05.1511593Z         "issock": false,
2025-08-01T03:52:05.1511775Z         "isuid": false,
2025-08-01T03:52:05.1511965Z         "mimetype": "text/plain",
2025-08-01T03:52:05.1512169Z         "mode": "0644",
2025-08-01T03:52:05.1512350Z         "mtime": 1754020323.5103428,
2025-08-01T03:52:05.1512557Z         "nlink": 1,
2025-08-01T03:52:05.1512838Z         "path": "/tmp/CHG123456789/rollback_crontab_pkrvmjbmru5nbw0_after.txt",
2025-08-01T03:52:05.1513174Z         "pw_name": "root",
2025-08-01T03:52:05.1513381Z         "readable": true,
2025-08-01T03:52:05.1513584Z         "rgrp": true,
2025-08-01T03:52:05.1513754Z         "roth": true,
2025-08-01T03:52:05.1513926Z         "rusr": true,
2025-08-01T03:52:05.1514087Z         "size": 28,
2025-08-01T03:52:05.1514247Z         "uid": 0,
2025-08-01T03:52:05.1514412Z         "version": "394016160",
2025-08-01T03:52:05.1514616Z         "wgrp": false,
2025-08-01T03:52:05.1514795Z         "woth": false,
2025-08-01T03:52:05.1514965Z         "writeable": true,
2025-08-01T03:52:05.1515287Z         "wusr": true,
2025-08-01T03:52:05.1515461Z         "xgrp": false,
2025-08-01T03:52:05.1515631Z         "xoth": false,
2025-08-01T03:52:05.1515819Z         "xusr": false
2025-08-01T03:52:05.1515983Z     }
2025-08-01T03:52:05.1516126Z }
2025-08-01T03:52:05.1516533Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:52:05.1517235Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:52:05.1517696Z Read vars_file 'vars.yaml'
2025-08-01T03:52:05.1517829Z 
2025-08-01T03:52:05.1518005Z TASK [Run crontab -l and allow errors] *****************************************
2025-08-01T03:52:05.1518552Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:71
2025-08-01T03:52:05.3338955Z <127.0.0.1> ESTABLISH LOCAL CONNECTION FOR USER: runner
2025-08-01T03:52:05.3339550Z <127.0.0.1> EXEC /bin/sh -c 'echo ~runner && sleep 0'
2025-08-01T03:52:05.3341706Z <127.0.0.1> EXEC /bin/sh -c '( umask 77 && mkdir -p "` echo /home/runner/.ansible/tmp `"&& mkdir "` echo /home/runner/.ansible/tmp/ansible-tmp-1754020325.1594229-2994-146109903925154 `" && echo ansible-tmp-1754020325.1594229-2994-146109903925154="` echo /home/runner/.ansible/tmp/ansible-tmp-1754020325.1594229-2994-146109903925154 `" ) && sleep 0'
2025-08-01T03:52:05.3344228Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/command.py
2025-08-01T03:52:05.3345767Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-28736uyt2c5x/tmp0y2y2_um TO /home/runner/.ansible/tmp/ansible-tmp-1754020325.1594229-2994-146109903925154/AnsiballZ_command.py
2025-08-01T03:52:05.3347884Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754020325.1594229-2994-146109903925154/ /home/runner/.ansible/tmp/ansible-tmp-1754020325.1594229-2994-146109903925154/AnsiballZ_command.py && sleep 0'
2025-08-01T03:52:05.3350761Z <127.0.0.1> EXEC /bin/sh -c 'sudo -H -S -n  -u root /bin/sh -c '"'"'echo BECOME-SUCCESS-dfmrdsrhuxnmsudpfihjcdflgodsxtoc ; /opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754020325.1594229-2994-146109903925154/AnsiballZ_command.py'"'"' && sleep 0'
2025-08-01T03:52:05.3352968Z <127.0.0.1> EXEC /bin/sh -c 'rm -f -r /home/runner/.ansible/tmp/ansible-tmp-1754020325.1594229-2994-146109903925154/ > /dev/null 2>&1 && sleep 0'
2025-08-01T03:52:05.3353862Z changed: [localhost] => {
2025-08-01T03:52:05.3354218Z     "changed": true,
2025-08-01T03:52:05.3354516Z     "cmd": [
2025-08-01T03:52:05.3354795Z         "crontab",
2025-08-01T03:52:05.3355073Z         "-l"
2025-08-01T03:52:05.3355343Z     ],
2025-08-01T03:52:05.3355613Z     "delta": "0:00:00.002945",
2025-08-01T03:52:05.3355977Z     "end": "2025-08-01 03:52:05.311554",
2025-08-01T03:52:05.3356274Z     "failed_when_result": false,
2025-08-01T03:52:05.3356501Z     "invocation": {
2025-08-01T03:52:05.3356693Z         "module_args": {
2025-08-01T03:52:05.3356909Z             "_raw_params": "crontab -l",
2025-08-01T03:52:05.3357153Z             "_uses_shell": false,
2025-08-01T03:52:05.3357359Z             "argv": null,
2025-08-01T03:52:05.3357554Z             "chdir": null,
2025-08-01T03:52:05.3357752Z             "creates": null,
2025-08-01T03:52:05.3357958Z             "executable": null,
2025-08-01T03:52:05.3358178Z             "expand_argument_vars": true,
2025-08-01T03:52:05.3358415Z             "removes": null,
2025-08-01T03:52:05.3358606Z             "stdin": null,
2025-08-01T03:52:05.3358811Z             "stdin_add_newline": true,
2025-08-01T03:52:05.3359048Z             "strip_empty_ends": true
2025-08-01T03:52:05.3359254Z         }
2025-08-01T03:52:05.3359405Z     },
2025-08-01T03:52:05.3359550Z     "msg": "",
2025-08-01T03:52:05.3359709Z     "rc": 0,
2025-08-01T03:52:05.3360315Z     "start": "2025-08-01 03:52:05.308609",
2025-08-01T03:52:05.3360542Z     "stderr": "",
2025-08-01T03:52:05.3360709Z     "stderr_lines": [],
2025-08-01T03:52:05.3361070Z     "stdout": "",
2025-08-01T03:52:05.3361244Z     "stdout_lines": []
2025-08-01T03:52:05.3361422Z }
2025-08-01T03:52:05.3361834Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:52:05.3362521Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:52:05.3362975Z Read vars_file 'vars.yaml'
2025-08-01T03:52:05.3363106Z 
2025-08-01T03:52:05.3363303Z TASK [Save crontab output to file (even if empty) for before rollback] *********
2025-08-01T03:52:05.3363870Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:98
2025-08-01T03:52:05.3447110Z skipping: [localhost] => {
2025-08-01T03:52:05.3447493Z     "changed": false,
2025-08-01T03:52:05.3447919Z     "false_condition": "not rollback_before_stat.stat.exists",
2025-08-01T03:52:05.3448376Z     "skip_reason": "Conditional result was False"
2025-08-01T03:52:05.3448666Z }
2025-08-01T03:52:05.3449083Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars/vars.yaml"
2025-08-01T03:52:05.3449979Z looking for "vars.yaml" at "/home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/vars.yaml"
2025-08-01T03:52:05.3450666Z Read vars_file 'vars.yaml'
2025-08-01T03:52:05.3450804Z 
2025-08-01T03:52:05.3450997Z TASK [Failure message if saving crontab failed for before rollback file] *******
2025-08-01T03:52:05.3451565Z task path: /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook/cronjob_jobs.yaml:107
2025-08-01T03:52:05.3593198Z fatal: [localhost]: FAILED! => {
2025-08-01T03:52:05.3593588Z     "changed": false,
2025-08-01T03:52:05.3594136Z     "msg": "Custom Error: Failed to save crontab output because the file /tmp/CHG123456789/rollback_crontab_pkrvmjbmru5nbw0_before.txt already exists."
2025-08-01T03:52:05.3594683Z }
2025-08-01T03:52:05.3594768Z 
2025-08-01T03:52:05.3594916Z PLAY RECAP *********************************************************************
2025-08-01T03:52:05.3595363Z localhost                  : ok=6    changed=2    unreachable=0    failed=1    skipped=2    rescued=0    ignored=0   
2025-08-01T03:52:05.3595701Z 
2025-08-01T03:52:05.4004318Z ##[error]Process completed with exit code 2.
2025-08-01T03:52:05.4059482Z Post job cleanup.
2025-08-01T03:52:05.5146599Z Post job cleanup.
2025-08-01T03:52:05.6058308Z [command]/usr/bin/git version
2025-08-01T03:52:05.6093540Z git version 2.50.1
2025-08-01T03:52:05.6136778Z Temporarily overriding HOME='/home/runner/work/_temp/e81c1bdf-2c0f-44d3-a125-f30c94d57452' before making global git config changes
2025-08-01T03:52:05.6138089Z Adding repository directory to the temporary git global config as a safe directory
2025-08-01T03:52:05.6143500Z [command]/usr/bin/git config --global --add safe.directory /home/runner/work/ansible-cronjobs-playbook/ansible-cronjobs-playbook
2025-08-01T03:52:05.6178533Z [command]/usr/bin/git config --local --name-only --get-regexp core\.sshCommand
2025-08-01T03:52:05.6211199Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'core\.sshCommand' && git config --local --unset-all 'core.sshCommand' || :"
2025-08-01T03:52:05.6437848Z [command]/usr/bin/git config --local --name-only --get-regexp http\.https\:\/\/github\.com\/\.extraheader
2025-08-01T03:52:05.6460280Z http.https://github.com/.extraheader
2025-08-01T03:52:05.6473136Z [command]/usr/bin/git config --local --unset-all http.https://github.com/.extraheader
2025-08-01T03:52:05.6503672Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'http\.https\:\/\/github\.com\/\.extraheader' && git config --local --unset-all 'http.https://github.com/.extraheader' || :"
2025-08-01T03:52:05.6827593Z Cleaning up orphan processes

```