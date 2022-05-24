Type: HUDShowFlagExtensions


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDShowFlagExtensions
	static System.Boolean ShouldShowHUD(ProjectM.HUDShowFlag showFlag, ProjectM.UI.CharacterHUDEntry/Data& data)

		if (showFlag > 4)

		    if (showFlag != 4)
		    endif
            

		    if (showFlag == 4)
                goto INSN_182B91C75
            endif
		endif
        

		if (showFlag <= 2)
            goto INSN_182B91C8E
        endif

		INSN_182B91C8E:

		if (showFlag <= 8)
            goto INSN_182B91CA1
        endif

		INSN_182B91CA1:
		return True


