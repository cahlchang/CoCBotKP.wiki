Welcome to the CoCNonKP wiki!

## CHARA SHEET

### Initial sheet
```
# your slack workspace

/cc init http://${YOUR_CHARASHEET_PAGE}
```
Your character sheet will be set.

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

```

### Join
### KP Order
### KP 
### Hide roll dice

## Junk
### 景気づけ
### 素振り
### 起床ガチャ
### お祈り

## Debug
### Get
### Get State
