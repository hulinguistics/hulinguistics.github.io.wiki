記事作成でよく使う記法の一覧です

---

## 見出し

`# 見出し1` は記事タイトルとして, 原則記事1本につき1つのみ使います.  
`# 見出し2` 以下は適宜良いように使ってください.

**記述例**

```md
# 見出し1
## 見出し2
### 見出し3
#### 見出し4
```

**表示例**

# 見出し1

## 見出し2

### 見出し3

#### 見出し4

---

## 箇条書きリスト

**記述例**

```md
- リスト1
    - リスト1_1
        - リスト 1_1_1
    - リスト1_2
- リスト2
```

**表示例**

- リスト1
    - リスト1_1
        - リスト 1_1_1
    - リスト1_2
- リスト2

---

## 番号付きリスト

**記述例**

```md
1. 番号付きリスト1
    1. 番号付きリスト1_1
    1. 番号付きリスト1_2
1. 番号付きリスト2
1. 番号付きリスト3
```

**表示例**

1. 番号付きリスト1
   1. 番号付きリスト1_1
   1. 番号付きリスト1_2
1. 番号付きリスト2
1. 番号付きリスト3

---

## カスタムコンテナ (色付き)

**記述例**

```md
::: details カスタム見出し

折りたたまれて表示

:::

::: info カスタム見出し

灰色で表示

:::

::: tip カスタム見出し

緑色で表示

:::

::: warning カスタム見出し

橙色で表示

:::

::: danger カスタム見出し

赤色で表示

:::
```

**表示例**  

※コンテナは github 編集中のプレビュー機能では反映されません 

![custom container image](https://lh3.googleusercontent.com/pw/AL9nZEUdOkS5W59P6vqP-BjOVwMuIfy8PIqcAomYkmZQYCcTLKpRWvNO9DOT6i8ywv4HYg5XJPZhMhDNS_WF5EXVZt6zRpm4Ov6C2tvJvHgDF7EbAPYjnTBzZq4EYGwzHN71Z4tkPVSUqL8DB2imgn4-x20=w700-h539-no?authuser=0)

---

## 引用

**記述例**

```md
> 気合いやで ここまでぶち込め
>
>> 【来いや～】
>>
> お前のﾎﾞｰﾙが欲しいのは
>
>> 【ワイや～】
>>
> ここらで打たんとﾜﾃ泣くで
>
>> 【おいよ～】
>>
> とびきりﾃﾞﾗいの持って来い
>
>> 【ここや～】
```

**表示例**

> 気合いやで ここまでぶち込め
>
>> 【来いや～】
>>
> お前のﾎﾞｰﾙが欲しいのは
>
>> 【ワイや～】
>>
> ここらで打たんとﾜﾃ泣くで
>
>> 【おいよ～】
>>
> とびきりﾃﾞﾗいの持って来い
>
>> 【ここや～】

---

## 表

**記述例**

```md
| ヘッダー1 | ヘッダー2 | ヘッダー3 |
|:--|:--:|--:|
| 左揃え | 中央揃え | 右揃え |
| > | 左右結合 | 上下結合 |
| a | b | ^ |
| c | d | ^ |
```

**表示例**  

※セルの結合は github 編集中のプレビュー機能では反映されません  

![table image](https://lh3.googleusercontent.com/pw/AL9nZEWyQBAqg4puvKiY7HK9xWHxfnmcalmHNGsBS3kO8oejkYfnk72ALJTNu-EaYB0XKN7VkE7Au9sBMpRFrDZUp7vE_RyofsC5wrTuVHUjbESG_-bYdvFpap63YBW_MPqTAJlESxRZ6Xhb6tfwQVntrNA=w483-h340-no?authuser=0)

---

## 画像埋め込み

**記述例**

```md
<!--![代替テキスト](画像ファイルor画像URL "画像タイトル")-->

![北海道のキャラクター](hokkaido_kun.jpg "北海道くん")
```

**表示例**  

![北海道のキャラクター](https://lh3.googleusercontent.com/pw/AL9nZEVWsF9yqwq9xgCQFvD-1KfhZhq4WJj8ts5PnreIzCfBVRlolgOluLVNo7l21LTvE83wTocPNwC-FzUFEtZ7VLtzQSIhtKLrmT_AL-SQWsi0XWPTrkZpgWhmk5_ztEzrZU_FqBHK9wcg7LMS02JZ9Sc=s300-no?authuser=0 "北海道くん")

---

## 斜体・太字

**記述例**

```md
*italic*  
**bold**  
***italic + bold***
```

**表示例**

*italic*  
**bold**  
***italic + bold***

---

## フォント指定

**記述例**

```html
<span cyrs>азъбѹкꙑ</span>
<span glag>ⰰⰸⱏⰱⱆⰽⱏⰹ</span>
<span hans>简体字</span>
<span hant>繁體字</span>
```

**表示例**  

※`<span>~</span>` によるフォント指定は github 編集中のプレビュー機能では反映されません

![font image](https://lh3.googleusercontent.com/pw/AL9nZEW44OuYBKqOc8PjWKXJwjSxlvnobLfvNhYe1BPBccaomu98QfIxPr1jzDFQMHGLeFm30YIlvZMwQ98CWXyvzQ5yX2NQI5bWFovCaPXhaFw3PHqd_uwiRYgMf0RA-T_myKj-MeaZoJMuW8kcYqWdRsk=w295-h184-no?authuser=0)

---

## 取り消し線

**記述例**

```md
~~取り消し~~
```

**表示例**

~~取り消し~~

---

## リンク

**記述例**

```md
<!--[タイトル](URL)-->
[Wiktionary](https://en.wiktionary.org/wiki/Wiktionary:Main_Page)
```

**表示例**  
[Wiktionary](https://en.wiktionary.org/wiki/Wiktionary:Main_Page)

---

## 脚注

**記述例**

```md
アレ[^1]のためにはアレ[^2]せんと

[^1]:優勝のこと
[^2]:守備力向上のこと
```

**表示例**  
アレ[^1]のためにはアレ[^2]せんと

[^1]:優勝のこと
[^2]:守備力向上のこと

---

## 改行

ファイルに書き込む際に行う改行は, HP上では半角スペースになります.  
HP上で改行させたい場合は, `半角スペース×2 + 改行` で改行してください.  
ただし表のセル内部など, `半角スペース×2 + 改行` を使えない場所では `<br>` を使用してください. 

**記述例**

```html
第壱話  <!--半角スペース×2-->
使<br>徒、襲来
```

**表示例**  
第壱話  
使<br>徒、襲来