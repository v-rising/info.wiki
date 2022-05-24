Type: HUDShowFlagExtensions


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDShowFlagExtensions
	static System.Boolean ShouldShowHUD(ProjectM.HUDShowFlag showFlag, ProjectM.UI.CharacterHUDEntry/Data& data)

		if (showFlag > 4)

		    if (showFlag != 4)
		    endif
            

		    if (showFlag == 4)
                goto INSN_1812711B5
            endif
		endif
        

		if (showFlag <= 2)
            goto INSN_1812711CE
        endif

		INSN_1812711CE:

		if (showFlag <= 8)
            goto INSN_1812711E1
        endif

		INSN_1812711E1:
		return True


