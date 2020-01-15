# クラスの基本構成

```
/*
 * Copyright
 * License などについて記述。
 *
 */

package com.learning.javabasics;

/**
 * ClassABC.java
 * 
 * クラスないようについて記述。
 * クラス名はなるべく名詞。　先頭の文字は大文字アルファベット。
 */
public class ClassABC {
    private int a,b,c;

    /**
     * コンストラクタ。
     */
    public ClassABC () {
        a = 1;
        b = 2;
        c = 3;
    }

    /**
     * ABCをまとめてセットします。
     */
　　public void setABC(int a, int b, int c) {
        this.a = a;
        this.b = b;
        this.c = c;
    }

    /** 
     *  Aをゲットします。
     */
    public int getA () {
        return a;
    }
}

```