# Stormzilla Addon

> **This is an unofficial fan work. It is not affiliated with or endorsed by Toho Co., Ltd. or Geometa.**
> 本作は非公式の二次創作です。東宝株式会社およびGeometaとは一切関係ありません。

An addon for **Stormworks: Build and Rescue** that brings a giant kaiju to your world. It walks around, hunts vehicles, stomps them, and fires a heat ray.

The addon (Lua script and vehicles) is in [Releases](../../releases). The model, sounds and components are in the **Stormzilla mod** on the Steam Workshop, and you need both.

[日本語の説明はこちら](#日本語)

---

## Requirements

- Stormworks: Build and Rescue (tested on v1.15.29)
- **Industrial Frontier DLC**
- **Stormzilla mod** (Steam Workshop): https://steamcommunity.com/sharedfiles/filedetails/?id=3853894570

## Installation

Install video: [VIDEO_URL](https://www.youtube.com/watch?v=qLbGU1BwetY)

1. Subscribe to the Stormzilla mod on the Workshop.
2. Download the zip from the [Releases](../../releases) page.
   Don't use "Code > Download ZIP". It adds an extra folder level and the game won't find the addon.
3. Press `Windows key + R`, paste `%APPDATA%\Stormworks\data` and press Enter.
4. Extract the zip there. It contains a `missions` folder, so it works whether or not you already have one.
   It should end up as:
   ```
   %APPDATA%\Stormworks\data\missions\Crocmove\playlist.xml
   ```
5. Create a **new world** and enable both the "Stormzilla" mod and the "Stormzilla" addon (it's under the **Saved** tab, not Workshop).
6. In game, type `?godzilla spawn` in chat.

The addon does not update automatically. To update, delete the old `Crocmove` folder and put the new one in its place.

## Commands

Type `?godzilla <command>` in chat. Defaults are in ( ). `?godzilla` alone shows the version and the command list.

| Command | Description |
| --- | --- |
| `spawn` | Spawn it 50 m ahead of you. It wanders around afterwards |
| `despawn` | Remove it |
| `kill` | Kill it on the spot (no respawn) |
| `go x [y] z` | Walk to the given coordinates |
| `here` | Walk to your position |
| `tp x y z` / `tp here` | Teleport it (here = 50 m ahead of you) |
| `stop [off]` | Hold position and ignore everything |
| `follow [off]` | Follow you (off) |
| `hunt [off]` | Chase the nearest vehicle with a player aboard (off) |
| `fire x [y] z` / `here` / `off` | Fire the heat ray at a point, after closing to 1500 m |
| `breath on / off / fill / info` | Heat ray on/off, fill the gauge, show status (on) |
| `maxhp n / off` | Max HP (100,000) |
| `regen % / off` | HP regen per second, starting 15 s after the last hit (0.7%) |
| `bodymin n / off` | Hits on the body under n damage per tick are ignored (100) |
| `hitbox [off]` | Hitboxes (on) |
| `aggro on / off` | Auto-chase vehicles that stay within 500 m (on) |
| `stomp on / off` | Crush vehicles underfoot (on) |
| `stuck on / off` | Auto-recover when stuck on terrain (on) |
| `wild on / off` | Remove wild crocodiles (on) |
| `info [speed]` | Show status; speed toggles the speed readout (hidden) |
| `roar` | Roar |
| `hitlog on / off` | Show damage numbers where it is hit (on) |
| `log on / off` | Detailed chat log (off) |

## Troubleshooting

- **No `missions` folder**: it only exists if you've made an addon before. Extracting the release zip into `%APPDATA%\Stormworks\data` creates it.
- **The addon isn't in the list**: check the Saved tab, and check the path above (not `Crocmove\Crocmove`).
- **Nothing happens when I type `?godzilla`**: addons can only be added to a new world, not an existing save. In multiplayer, the host needs the addon.
- **"spawn failed"**: the Industrial Frontier DLC is required.
- **Still not working**: putting `Crocmove` in `C:\Program Files (x86)\Steam\steamapps\common\Stormworks\rom\data\missions` may work, but it gets wiped when the game updates or you verify files.

If none of this helps, open an issue and describe what happens.

## Why isn't the addon on the Workshop?

The Workshop does not accept addons that contain modded parts. If Geometa starts allowing them, the addon will move there.

## Credits

- Model / animation: Yonekura
- Mod & addon: Yonekura

---

## 日本語

Stormworks: Build and Rescue に巨大怪獣を出現させるアドオンです。歩き回り、乗り物を追いかけ、踏み潰し、熱線を吐きます。

アドオン(Luaスクリプトと車両)は [Releases](../../releases) にあります。モデル・音声・パーツは Steam ワークショップの **Stormzilla MOD** に入っているので、両方が必要です。

### 必要なもの

- Stormworks: Build and Rescue(v1.15.29で動作確認)
- **Industrial Frontier DLC**
- **Stormzilla MOD**(Steamワークショップ): https://steamcommunity.com/sharedfiles/filedetails/?id=3853894570

### 導入方法

導入動画: [VIDEO_URL](https://www.youtube.com/watch?v=qLbGU1BwetY)

1. ワークショップでStormzilla MODをサブスクライブする
2. [Releases](../../releases) ページからzipをダウンロードする
   「Code > Download ZIP」は使わないでください。フォルダが一段増えて、ゲームが読み込めなくなります
3. Windowsキー+Rを押して `%APPDATA%\Stormworks\data` を貼り付け、Enterで開く
4. そこにzipを展開する。zipの中に `missions` フォルダが入っているので、元々 `missions` があってもなくても大丈夫です
   最終的に次の形になるようにしてください:
   ```
   %APPDATA%\Stormworks\data\missions\Crocmove\playlist.xml
   ```
5. **新しいワールド**を作成し、「Stormzilla」のMODとアドオンを両方有効にする(アドオンはWorkshopではなく**保存済み(Saved)**タブにあります)
6. ゲーム内のチャットで `?godzilla spawn` と入力する

アドオンは自動更新されません。更新するときは古い `Crocmove` フォルダを削除して、新しいものに差し替えてください。

### コマンド

チャットに `?godzilla <コマンド>` の形で入力します。一覧は英語版の表を参照してください。`?godzilla` だけを入力すると、バージョンとコマンド一覧が表示されます。

### トラブルシューティング

- **`missions` フォルダがない**: アドオンを作ったことがない場合は存在しません。Releasesのzipを `%APPDATA%\Stormworks\data` に展開すれば作られます
- **アドオンが一覧に出ない**: Savedタブを確認し、上の配置になっているか確認してください(`Crocmove\Crocmove` になっていないか)
- **`?godzilla` が反応しない**: アドオンは新しく作るワールドにしか追加できません。マルチプレイではホスト側にアドオンが必要です
- **「spawn failed」と出る**: Industrial Frontier DLCが必要です
- **それでも動かない**: `C:\Program Files (x86)\Steam\steamapps\common\Stormworks\rom\data\missions` に置くと動く場合があります。ただしアップデートや整合性チェックで消えます

解決しない場合はIssueで状況を教えてください。

### クレジット

- モデル / アニメーション: Yonekura
- MOD & アドオン: Yonekura
