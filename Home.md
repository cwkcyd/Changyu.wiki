# Git使用
[git tag](https://git-scm.com/book/zh/v1/Git-%E5%9F%BA%E7%A1%80-%E6%89%93%E6%A0%87%E7%AD%BE)
#打标签
git tag vTag(版本号）
git tag -a vTag -m "msg"
##签署标签-s sign
git tag -s vTag -m "msg"
##验证标签-v verify
git tag -v vTag

#显示
git show [vTag]
git tag //列出所有tag
git tag -l "v1.*" //列出符合条件的tags

#推送
git push origin vTag
git push origin --tags //推送所有本地tags

