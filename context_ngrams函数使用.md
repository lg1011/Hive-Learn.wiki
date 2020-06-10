/**
 * 语法：
 *     context_ngrams(expr, array<string1,string2,…>, int k, int pf)
 * 估算符合指定上下文的前K个最频繁的词(n-gram)，
 * 第二个参数指定指定n-gram元素位置的字符串，空值代表必须由n-gram元素填充的“blank”。
 * 主表达式必须是字符串数组，如sentences()的返回类型UDF。
 * 第二个参数指定上下文——例如，array（“i”，“love”，null）——它将估计主表达式中短语“i love”后面的前“k”个单词。
 * 可选的第四个参数“pf”控制启发式使用的内存。较大的值将产生更好的精度，但使用更多的内存
 * SELECT context_ngrams(sentences(lower(review)), array("i", "love", null, null), 10) FROM movies
 * 试图在一个自由形式的自然语言电影评论数据库中确定“我爱”后面的10个最常见的两个词短语。
 */

SET hive.exec.mode.local.auto=true;

SELECT context_ngrams(sentences("Bananas Bananas I Love apples pears I Love peaches bananas"), array("I", "Love", null, null), 10) str;