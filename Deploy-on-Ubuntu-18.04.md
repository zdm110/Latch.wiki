## 安装基本工具
`sudo apt-get install autoconf `
`sudo apt-get install build-essential`
`sudo apt-get install pkg-config`

## 修改opengrok版本（以2021-9-15最新的1.7.18为例）
--- a/oneKey.sh                                                                                                                                     +++ b/oneKey.sh                                                                                                                                     @@ -41,7 +41,7 @@ platOsType=macos                                                                                                                   # mac | linux                                                                                                                                       platCategory=mac                                                                                                                                    # OpenGrok info globally marked here                                                                                                               -OpenGrokVersion=1.3.2                                                                                                                              +OpenGrokVersion=1.7.18


## 使用oneKey.sh脚本一键安装
`bash oneKey.sh install`
