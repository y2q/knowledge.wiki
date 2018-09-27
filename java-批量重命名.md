```
package com.yineq.test.util;

import java.io.File;
import java.util.Map;
import java.util.Map.Entry;


/**
 * 重命名类
 * @author yineq
 */
public class RenameUtil {

    /**
     * 批量重命名
     * @param path
     * @param replacementChain
     */
    public static void multiRename(String path,ReplacementChain replacementChain){
        File file = new File(path);
        boolean isDirectory = file.isDirectory();

        /** 如果不是文件夹，就返回* */
        if(!isDirectory){
            System.out.println(path + "不是一个文件夹！");
            return;
        }

        String[] files = file.list();
        File f = null;
        String filename = "";
        String oldFileName = ""; //之前的名字
        /** 循环遍历所有文件* */
        for(String fileName : files){
            oldFileName = fileName;
            Map<String, String> map = replacementChain.getMap();
            for (Entry<String, String> entry : map.entrySet()) {
                fileName = fileName.replace(entry.getKey(), entry.getValue());
            }
            System.out.println(fileName);
            fileName = fileName.substring(12,17)+".jpg";
            System.out.println(fileName);
            f = new File(path + "\\" + oldFileName); //输出地址和原路径保持一致
            f.renameTo(new File(path + "\\" +  fileName));
        }
        System.out.println("恭喜，批量重命名成功！");
    }

    public static void main(String[] args) {
        ReplacementChain replacementChain = new ReplacementChain();
        replacementChain.addRegulation("【我是一个好长好长的前缀哦】~~~~~", "").addRegulation("（我是萌萌的小尾巴）", "");
        RenameUtil.multiRename("E:\\SERVER_REPOS\\Document\\菜谱数据\\电压力锅\\菜谱主图片文件夹\\30道无极调压食谱\\缩略图", replacementChain);
//        for (int i = 31001 ;i<31031;i++){
//            RenameUtil.multiRename("E:\\SERVER_REPOS\\Document\\菜谱数据\\电压力锅\\菜谱步骤图片文件夹\\30道无极调压食谱\\"+i, replacementChain);
//        }
    }
}
```