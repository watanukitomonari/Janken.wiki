プロダクトバックログアイテムの選択
プロダクトバックログから今回のスプリントで行うタスクを選択して Doing に移します。
次はゲームクリアの処理を作りましょう。


詳細設計 (詳細仕様書４の作成)
グークラス、チョキクラス、パークラスで未実装であった手の強弱を比較するcompareメソッドを実装する。
Gameクラスを作成し、勝敗判定（judgeメソッド）を行います。
Gu.java、Choki.java、 Pa.java
グークラス、チョキクラス、パークラス

グー、チョキ、パーを識別するために別個のクラスとして実装
継承：Handインタフェース
（必須実装）getHandNameeメソッド　：手の名前を返す　
（必須実装）compareメソッド　：手の強弱を比較する　（今回はメソッド名だけ定義、処理は実装しない）
手の名前を保持

＜今回の実装＞
compareメソッド　：手の強弱を比較する　
引数　強弱を判定する相手のじゃんけんの手
返値　整数値
自分の手が強い：１
相手が強い:ー１
引き分け：０

【詳細仕様】
Game.java
ジャンケンの勝敗を判定するクラス

＜今回の実装＞
judgeメソッド：ジャンケンの勝敗を判定するメソッド
引数 
Playerオブジェクト　p1 
Playerオブジェクト　ｐ2
処理
p1、p2プレイヤーが保持するじゃんけんの手（グーオブジェクト、チョキオブジェクト、パーオブジェクト）を参照する
p1のじゃんけんの手の	compareメソッドにｐ２のじゃんけんの手を渡して、勝ち負けを判定する
返り値
-1: p1の負け
0: ひきわけ
1: p1の勝ち
スプリントバックログの作成
今回は以下のようなスプリントバックログとなります
コーディング
スプリントバックログの内容に沿って、以下の様にコーディングします。
Guクラス・Chokiクラス・Paクラスで手の強弱を比較するcompareメソッドを実装する
引数　強弱を判定する相手のじゃんけんの手
返値　整数値
自分の手が強い：１
相手が強い:ー１
引き分け：０
（サンプルとしてはGuクラスのみ提示します）
public class Gu implements Hand {
   private String HAND_NAME = "グー";
   /**
    手の強弱を比較する。
    返り値 -1 : 自身が引数で指定した手より弱い
    　　　　0 : 自身が引数で指定した手と同じ
    　　　　1 : 自身が引数で指定した手より強い
    */
   public int compare(Hand hand) {
       if(hand instanceof Choki) {    //チョキ　vs グー（自分）
           return 1;
       } else if(hand instanceof Pa) {    //パー　vs グー（自分）
           return -1;
       } else {
           return 0;    //グー　vs グー（自分）
       }
   }
   public String getHandName() {
       return this.HAND_NAME;
   }
}

Gameクラスでジャンケンの勝敗を判定するjudgeメソッドを実装する
引数 
Playerオブジェクト　p1 
Playerオブジェクト　ｐ2
処理
p1、p2プレイヤーが保持するじゃんけんの手（グーオブジェクト、チョキオブジェクト、パーオブジェクト）を参照する
p1のじゃんけんの手の	compareメソッドにｐ２のじゃんけんの手を渡して、勝ち負けを判定する
返り値
-1: p1の負け
  0: ひきわけ
  1: p1の勝ち
Game.java
public class Game {
   //返り値
   //-1: p1の負け
   // 0: ひきわけ
   // 1: p1の勝ち
   public int judge(Player p1, Player p2) {
       //TODO:nullチェック
       return p1.getHand().compare(p2.getHand());
   }
}

Main.java
勝敗判定を追加する
Main.java
メインクラス
ジャンケンゲームのゲーム制御をおこなう

キーボードからの入力を可能にする

入力された文字列が「1」なら、グー、「２」ならチョキ、「３」ならパーをユーザのジャンケンの手として保持する

エラー処理

入力された文字列が１，２，３以外の場合は、ゲームを終了する

入力が行われなかった（Enterのみ）の場合は、「1-3の値を入力してください。」と表示させてゲームを終了する。

例外を実装する

ランダムなジャンケンの手をCPUプレイヤーにセットする


＜今回の実装＞

勝敗を決定する

  //comの手を生成

       com.createRandomHand();

//        //以降にテストコードを追加して検証を行う

//        System.out.println("ランダムなジャンケンの手をCPUにセットする");

//        System.out.println(com.getHand().getHandName());



       //勝敗決定

       int result = game.judge(user, com);


テスト
コーディングが終わったらテストします。

なお、今回はテストケースが多いので、Main.javaでテストせずに、テスト用のクラスを作成して行います。

テストケースを場合分けしたのちに、すべての想定される結果が出力されるかテストします。


上手く動作しなかった場合はデバッグして下さい。


下記のテストコードのサンプルでは、ユーザの手がグーの場合のみコーディングしておりますが、その他のテストも行ってください。


import java.io.BufferedReader;

import java.io.IOException;

import java.io.InputStreamReader;



public class TestCode {



   public static void main(String[] args) {

       Player user = new Player("ユーザ");

       Player com = new Player("CPU");

       Game game = new Game();



       user.setHand(new Gu());

       com.setHand(new Gu());

       System.out.println("user:G vs com:G ->"+game.judge(user, com));

//        0が表示されるはず



       user.setHand(new Gu());

       com.setHand(new Choki());

       System.out.println("user:G vs com:C ->"+game.judge(user, com));

//        1が表示されるはず



       user.setHand(new Gu());

       com.setHand(new Pa());

       System.out.println("user:G vs com:P ->"+game.judge(user, com));

//        -1が表示されるはず



   }

}


スプリントバックログアイテムの移動

スプリントレビュー、レトロスペクティブ、リリース
本来はその後スプリントレビュー、レトロスペクティブ、リリース作業があるのですが、今回は省略して次のスプリントに移ります。

なお、この時点でのプロダクトバックログの状態は次の通りです。

