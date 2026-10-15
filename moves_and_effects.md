# Moves and special effects(WIP)
## Categories
* Melee attack
* Range Attack
* Explosive Moves
* Status Moves
## Melee Attack
Most of the physical moves and some special moves belong to melee attack. Pokemon will try to approach the target and attack if it reaches the target.
Currently there is only one special effect for the melee attack. Moves from quick_attack_like_move(can be found in fightorflight_moves.json) will allow the Pokemon to teleport the target's position and attack is it's not fully blocked from the target.
Special moves from special_contact_moves will be used as a melee attack move, but the damage calculation will still use the Special Attack.
## Range Attack
Most of the special moves and some physical moves belong to the range attack. Pokemon will try to use a variety of range attack methods from a position that is at a distance from the target.
### Category
* Normal Attack
* Ball and Bomb Moves
* Blast/Sound-based/Magic
* AOE
### Normal Attack
If a move doesn't have any other category, using this move will shoot a projectile that looks like an arrow. 
Physical moves from physical_single_arrow_moves will be used in this way.
### Ball and Bomb Moves
Shoot a bullet, the bullet will explode if it hits something. If this move is included in single_tracing_bullet_moves or multiple_tracing_bullet_moves, it will trace its target and fly much slower.
Physical moves listed here will be used as a range attack move.
#### Moves in this category:
* Moves in single_bullet_moves
* Moves in multiple_bullet_moves
* Moves in single_tracing_bullet_moves
* Moves in multiple_tracing_bullet_moves
### Blast/Sound-based/Magic
Moves that fall into this category don't rely on projectiles, they deal the damage instantly. The damage will be multiplied by indirect_attack_move_power_multiplier(the default value is 0.8) as using these moves doesn't need to aim.
#### Moves in this category:
* Moves in single_beam_moves。
* Moves in magic_attack_moves。
* Moves in sound_based_moves。
### AOE
These moves will create an area of effect at the target's position. It will be activated after a short period of time and deal the damage.
#### Moves in this category:
* Moves in delayed_aoe_at_target_position
#### Special Effects:
To trigger the following special effects, the move should be written into delayed_aoe_at_target_position first.
* Moves in delayed_aoe_can_float can be created in the air. Or it will lock on the block beneath the target. It might be hard to attack the target in the air or in the water.
* delayed_aoe_rise_up_tornado: Visual effect, will create a tornado.
* delayed_aoe_bounding_whirlpool: Will create a spin, slow the target on hit.
* delayed_aoe_is_instant: Moves listed here will stop being activated after its first activation.
## Explosive Moves
Approach the target and explode instantly.
### Moves in this category:
* Moves in explosive_moves
## Status Moves
You need to command the Pokemon manually if you want to use the status moves. You need to select a move again after selecing it once.(Right click with Poke Staff again or hit the hotkey again) You might need the Poke Staff added by this mod.
### Available Moves：
* Moves in self_targeting_status_move
* Spikes, Stealth Rock, Toxic Spikes, Sticky web
# Changes
* 0.11.2 might fix the bug that multiple_bullet_moves and multiple_tracing_bullet_moves is not working correctly.
## Special Effects

# 招式和特殊效果(WIP)
## 分类
* 近战攻击
* 远程攻击
* 自爆类
* 变化招式
## 近战攻击
大部分物理招式和少部分特殊招式都属于近战攻击。宝可梦会尝试接近目标并在碰到目标后攻击。
目前近战攻击只有一种特殊效果：使用写在fightorflight_moves.json的quick_attack_like_move中的招式的宝可梦会在没有完全阻碍的时候传送到目标周围发动攻击。
  
写在special_contact_moves中的特殊招式会被作为近战攻击使用，招式的伤害计算仍然使用特攻。
## 远程攻击
大部分特殊招式和少部分物理招式都属于远程攻击。宝可梦会尝试在离目标一定距离的位置使用多样的远程攻击手段。
### 分类
* 普通攻击
* 球/弹类
* 波动类/音波类/魔法类
* AOE类
### 普通攻击
如果一个招式没有其他的分类，使用这个招式就会射出一个投射物，类似于箭。
physical_single_arrow_moves中的物理招式会作为这种类型的招式被使用
### 球/弹类
发射出一个子弹，击中目标引起爆炸。如果招式属于single_tracing_bullet_moves或multiple_tracing_bullet_moves，则会具有追踪功能，同时飞行速度会大幅减慢。
这类招式中的物理招式会被识别为远程攻击招式
#### 属于这类的招式
* single_bullet_moves中的招式。
* multiple_bullet_moves中的招式。
* single_tracing_bullet_moves中的招式。
* multiple_tracing_bullet_moves中的招式。
### 波动类/音波类/魔法类
这类招式不借助投射物造成伤害，在锁定目标后便能造成伤害。造成的伤害会乘以一个indirect_attack_move_power_multiplier（默认值为0.8）作为它们不用命中目标的平衡。
#### 属于这类的招式
* single_beam_moves中的招式。
* magic_attack_moves中的招式。
* sound_based_moves中的招式。
### AOE类
这类招式使用时会在目标脚下创建一个特效范围，一段时间后触发并造成伤害。
#### 属于这类的招式
* delayed_aoe_at_target_position中的招式
#### 特殊效果
触发特殊效果需要先被写入delayed_aoe_at_target_position。
* delayed_aoe_can_float中的招式可以在空中攻击，否则会瞄准目标底下的方块，会难以击中水中和空中的目标。
* delayed_aoe_rise_up_tornado 视觉效果，龙卷风类。
* delayed_aoe_bounding_whirlpool 属于旋涡类，被击中的目标会获得缓慢。碰撞箱较低。
* delayed_aoe_is_instant中的招式只会进行一次判定，旋涡类招式不在里面，因此它们可以造成多次伤害和缓慢。
## 自爆类
接近目标并爆炸，瞬发。
### 属于这类的招式
explosive_moves中的招式
## 变化招式
玩家的宝可梦使用变化招式需要玩家手动下指令，需要先切换至该技能并重新再选择一次。这需要本mod添加的宝可杖协助才能完成。
### 可用的招式：
* self_targeting_status_move中的招式
* 撒菱，隐形岩，毒菱，黏黏网
## 特殊效果

# 修改
* 0.11.2很可能会修复multiple_bullet_moves和multiple_tracing_bullet_moves的bug，使得这些技能能正常发射多个投射物