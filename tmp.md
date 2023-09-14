mkdir OpenHarmony
cd OpenHarmony
repo init -u https://gitee.com/OpenHarmony/manifest.git -b master --no-repo-verify
repo sync -c
repo forall -c 'git lfs pull'