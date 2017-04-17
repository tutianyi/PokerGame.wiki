## 扑克牌游戏（一）

### 实验目的
* 熟悉VS2010（或更高版本）环境
* 学习类和类的成员（属性、方法）的使用
### 实验内容和要求
* 编写一个发牌器（Dealer）程序；
* 发牌器可容纳一副扑克牌的54张牌（Cards），黑A~K，红A~K，梅A~K，方A~K，大鬼，小鬼；
* 发牌器可以进行洗牌（Shuffle），打乱牌面顺序；
* 发牌器可以进行发牌（Deal），调用一次发一张牌；
* 本程序不考虑玩家（Player）。
### 实验环境
* VS2010+

### 源代码
* Dealer.cs
``` c#
using System;

namespace PokerGame
{
    public class Dealer
    {
        public const int Count = 54;

        public Dealer()
        {
            string[] numbers = new string[]
                                   {
                                       "A","2","3","4",
                                       "5","6","7","8",
                                       "9","10","J","Q","K"
                                   };
            cards = new string[Count];
            
            cards[0] = "大王";
            cards[1] = "小王";
            for(int i=0;i<numbers.Length;i++)
            {
                cards[numbers.Length * 0 + i + 2] = "黑桃" + numbers[i];
                cards[numbers.Length * 1 + i + 2] = "红桃" + numbers[i];
                cards[numbers.Length * 2 + i + 2] = "梅花" + numbers[i];
                cards[numbers.Length * 3 + i + 2] = "方块" + numbers[i];
            }

            index = 0;
        }

        private string[] cards;

        private int index;

        public void Shuffle()
        {
            Random r = new Random(Guid.NewGuid().GetHashCode());
            for (int i = 0; i < 100; i++)
            {
                Swap(r.Next(Count), r.Next(Count));
            }
        }

        private void Swap(int place1, int place2)
        {
            string temp = cards[place1];
            cards[place1] = cards[place2];
            cards[place2] = temp;
        }

        public Card Deal()
        {
            return cards[index++];
        }
    }
}
```
