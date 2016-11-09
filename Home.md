2016fallcadp_hw README 格式:python 加密:agpl

gh-pages->setting->branches->master->gh-pages
2.git clone 2016fallcadp_hw

cd 2016fallcadp_hw

git branch 查看當前分支

git checkout  切換分支

git submodule add -b gh-pages 

git staus 檢查

git add -A 新增內容

git commit -m ""  標註此次更新的內容

git push origin gh-pages 推回遠端

1.radinsed半徑 2.diameter直徑 3.place放置 4.symmetrically對稱 5.lnitially開始 6.oriented定位 7.axes軸 8.indicated表示 9.respectively分別 10.parallel平行 11.extruding長出 12.automatically自動 13.coincident一模一樣 14.constraint約束 15.horizontal橫 16.perpendicular垂直 17.step圖

proxy設定:proxy.mde.tw 通訊阜:3128

刪除指令:git rm -rf

下載分支內的東西:git submodule update --init --recursive

子模組的對應版本更新到目前最新提交:git submodule foreach "(git checkout gh-pages; git pull)&"
