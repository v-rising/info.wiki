Type: MissionPerkEntry


	Generated Pseudocode:

	Declaring Type: MissionPerkEntry
	static System.Void RefreshData(MissionPerkEntry entry, MissionPerkEntry/Data data, ProjectM.ControllerType controllerType, ProjectM.UI.GridSelectionGroup`2<MissionPerkEntry,MissionPerkEntry/Data> parent, System.Boolean isMission)
		entry.CurrentData = constant2
		UnityEngine.UI.Image icon = entry.Icon

		icon.set_sprite()

		if ( == 0)
		    UnityEngine.UI.Image icon2 = entry.Icon

		    if ( != 0)
		    else
		        UnityEngine.Material disabled = entry.Disabled
		    endif
            

		    icon2.material = disabled
		endif
        
		UnityEngine.UI.Image highlight = entry.Highlight

		if (constant14 == 0)
            goto INSN_181E0735E
        endif

		UnityEngine.Color yellow = UnityEngine.Color.yellow

		INSN_181E0735E:

		if ( == 0)
            goto INSN_181E07377
        endif

		UnityEngine.Color green = UnityEngine.Color.green

		INSN_181E07377:

		UnityEngine.Color black = UnityEngine.Color.black

		highlight.set_color()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MissionPerkEntry
	System.Void .ctor()

		base..ctor()
		return


