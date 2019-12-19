Welcome to the CoCNonKP Document!

Table of Contents
=================

      * [CHARA SHEET](#chara-sheet)
         * [Initial sheet](#initial-sheet)
         * [Show status](#show-status)
      * [Update](#update)
         * [Update for charasheet page](#update-for-charasheet-page)
         * [Update with params](#update-with-params)
            * [arguments](#arguments)
      * [dice rolls](#dice-rolls)
         * [Dice roll](#dice-roll)
         * [Multi Dice Roll](#multi-dice-roll)
            * [exampla](#exampla)
         * [Skill roll](#skill-roll)
            * [arguments](#arguments-1)
         * [Param roll](#param-roll)
            * [arguments](#arguments-2)
            * [example](#example)
      * [KP COMMAND](#kp-command)
         * [KP Start](#kp-start)
         * [Join](#join)
         * [KP Order](#kp-order)
            * [example](#example-1)
         * [Hide roll dice](#hide-roll-dice)
      * [Junk](#junk)
      * [Debug](#debug)
         * [Get](#get)
         * [Get State](#get-state)

## CHARA SHEET

### Initial sheet
```
# your slack workspace

/cc init http://${YOUR_CHARASHEET_PAGE}
```
Your character sheet will be set.  
And Your slack's display_name will changed.

### Show status

```
/cc s
/cc status

# response
your current status
```
You can check your status.

## Update

### Update for charasheet page
```
/cc u
/cc update

# response
your current status
```

Your character sheet will be updated.

### Update with params

```
/cc u ${ANY_PARAM}(+|-)${NUMBER}
/cc update ${ANY_PARAM}(+|-)${NUMBER}

# response
your current status
```

#### arguments
```
ANY_PARAM     Update target parameter.  
+|-           Operant  
NUMBER        Fluctuating value  
```

## dice rolls
### Dice roll

```
/cc roll

# response
# 1~100
```

### Multi Dice Roll

```
/cc ${Dice_Count}d|D${Dice_Hedron_Number}( +|-....)

# result
${RESULT} 【ROLLED】
${Dice_Count}d|D${Dice_Hedron_Number}                 ${EACH_RESULT} [plus|minus] 
```

#### exampla
```
/cc 1d10+1d6-1d6
```

### Skill roll

```
/cc ${ANY_SKILL)(+|-|*|/)${NUMBER}

# response
@${YOUR_DISPLAY_NAME}
${success/fail} 【${skill}】 ${rolld_value}/${achieved_value} (${your_skill_value}${operant}${rev_value})

```
#### arguments
```
ANY_SKILL     Rolld target skill.  
+|-|*|/           Operant  
NUMBER        Fluctuating value  
```

### Param roll

```
/cc ${ANY_PARAM)(+|-|*|/)${NUMBER}

# response
@${YOUR_DISPLAY_NAME}
${success/fail} 【${parameter}】 ${rolld_value}/${achieved_value} (${your_param_value}${operant}${rev_value})

```
#### arguments
```
ANY_PARAM      Rolld target skill.  
+|-|*|/        Operant  
NUMBER         Fluctuating value  
```

#### example
```
/cc DEX*5
/cc CON*3
```

## KP COMMAND

### KP Start

```
/cc kp start

# response
Start a session.
Join command
/cc join ${YOUR_ID}
```
The session starts and the command for join command returns.

### Join

```
/cc join ${KP_ID}
```
You can join using KP's user_id.

### KP Order
```
/cc kp order ${TARGET}
# response
TARGET ORDER
1, ${USER_NAME_1} (12) 
2, ${USER_NAME_2} (8) 
3, ${USER_NAME_3} (7)
```

Sort participants by any value.

#### example
```
/cc kp order dex
```

### Hide roll dice
```
/cc hide ${SKILL}(${OPERANT}${VALUE}

```

Take secret action.
The result is sent to the KP.

## Junk
There are some prank commands
```
/cc pray
```

## Debug
### Get
```
/cc get
```
You can get your parameters.

### Get State
```
/cc getstate
```
You can get your state parameters.

