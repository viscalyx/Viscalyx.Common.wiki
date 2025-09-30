## SYNOPSIS
Pulls the latest changes from the upstream branch, optionally checking out a specified branch first.

## SYNTAX

```
Receive-GitBranch [[-BranchName] <String>] [[-UpstreamBranchName] <String>] [[-RemoteName] <String>]
 [-Checkout] [-Rebase] [[-Path] <String>] [-Force] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
The Receive-GitBranch command pulls the latest changes from the upstream branch.
It can optionally checkout a specified local branch first if the -Checkout switch
is used.
When the -Rebase switch is used, it fetches the upstream branch and
rebases the local branch using the fetched upstream branch instead of merging.

## EXAMPLES

### EXAMPLE 1
```
Receive-GitBranch
```

Pulls the latest changes into the current branch using the default git pull behavior.

### EXAMPLE 2
```
Receive-GitBranch -Checkout -BranchName 'feature-branch'
```

Checks out the 'feature-branch' and pulls the latest changes using the
default git pull behavior.

### EXAMPLE 3
```
Receive-GitBranch -Rebase
```

Fetches the upstream changes and rebases the current branch using the upstream branch.

### EXAMPLE 4
```
Receive-GitBranch -Checkout -BranchName 'feature-branch' -UpstreamBranchName 'develop' -Rebase
```

Checks out the 'feature-branch', fetches changes from the 'develop' upstream
branch, and rebases the local branch using the upstream 'develop' branch.

### EXAMPLE 5
```
Receive-GitBranch -RemoteName 'upstream' -UpstreamBranchName 'main' -Rebase
```

Fetches changes from the 'main' branch on the 'upstream' remote and rebases
the current branch using those changes.

### EXAMPLE 6
```
Receive-GitBranch -Path 'C:\repos\MyProject' -Checkout -BranchName 'feature-branch'
```

Temporarily changes to the 'C:\repos\MyProject' directory, checks out the
'feature-branch', pulls the latest changes, and then returns to the original directory.

## PARAMETERS

### -BranchName
Specifies the name of the local branch.
If -Checkout is specified, this branch
will be checked out first.
If not specified, defaults to 'main'.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: Main
Accept pipeline input: False
Accept wildcard characters: False
```

### -Checkout
Specifies that the command should checkout the specified branch before pulling.
By default, the command operates on the current branch.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Force
Forces the operation to proceed without confirmation prompts when similar
to -Confirm:$false.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Path
Specifies the path to the git repository directory.
If not specified,
uses the current directory.
When specified, the function will temporarily
change to this directory to perform git operations.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Rebase
Specifies that the command should fetch the upstream branch and rebase
the local branch using the fetched upstream branch instead of merging.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -RemoteName
Specifies the name of the remote repository.
If not specified, defaults to 'origin'.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: Origin
Accept pipeline input: False
Accept wildcard characters: False
```

### -UpstreamBranchName
Specifies the name of the upstream branch to pull from.
If not specified,
defaults to 'main'.
This parameter is used when rebasing to specify the
upstream branch for rebase operations.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: Main
Accept pipeline input: False
Accept wildcard characters: False
```

### -Confirm
Prompts you for confirmation before running the cmdlet.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: cf

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -WhatIf
Shows what would happen if the cmdlet runs.
The cmdlet is not run.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: wi

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### None
### This function does not accept pipeline input.
## OUTPUTS

### None
### This function does not return any output.
## NOTES
This function requires Git to be installed and accessible from the command line.

If you have configured 'git config --global pull.rebase true', the command's
default behavior will perform a rebase using git pull even without the -Rebase
switch.

## RELATED LINKS




