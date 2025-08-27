> [!IMPORTANT]  
> Cardea commands can only be invoked from server console.

## Format
All Cardea commands are a sub-command of `/cardea`. For each commands, you need to follow this format:
```
cardea <command> [argument]
```

## Commands
> [!NOTE]  
> The argument type for `pwd` is `StringArgumentType.word`, it will match the longest string of letters without spaces.

| **Command**  | **Argument**    | **Description**             |
|--------------|-----------------|-----------------------------|
| `pwd`        | `<password>`    | Set a password for Cardea   |
| `showpwd`    |                 | Show Cardea password        |
| `invalidate` | `<player name>` | Invalidate a player's login |
| `reload`     |                 | Reload configuration        |

