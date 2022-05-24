Type: <>c__DisplayClass34_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityTab/<>c__DisplayClass34_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityTab/<>c__DisplayClass34_0
	System.Void <SetupAbilityEntries>b__0(ProjectM.UI.VBloodAbilityEntry entry, ProjectM.UI.VBloodAbilityEntry/Data data)
		ProjectM.InputSystem inputSystem = this.inputSystem
		ulong local4 = 0

		entry.SetData(data, local4, inputSystem) //(Data& data, Nullable`1 currentMana, InputSystem inputSystem)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityTab/<>c__DisplayClass34_0
	System.Void <SetupAbilityEntries>b__1(System.Int32 index)
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.VBloodAbilityEntry,ProjectM.UI.VBloodAbilityEntry/Data> selectionGroup = this.selectionGroup

		System.Boolean boolean = selectionGroup.TryGetSelectedEntry()

		if (boolean != False)
		    ProjectM.UI.SelectAbilityTab <>4__this = this.<>4__this
		    System.Int32 selectedActiveAbilityIndex = <>4__this.SelectedActiveAbilityIndex

		    if (selectedActiveAbilityIndex != 3)

		        if (selectedActiveAbilityIndex == 2)
		        else
		        endif
                

		        if (1 == 0)
                    goto INSN_180669911
                endif
		        System.Action`2<System.Int32,ProjectM.PrefabGUID> onEntrySelection = <>4__this.OnEntrySelection

		        if (onEntrySelection == 0)
                    goto INSN_180669911
                endif
		          = local3.
		          = <>4__this.

		        onEntrySelection.Invoke()
		        ProjectM.UI.SelectAbilityTab <>4__this2 = this.<>4__this

		        INSN_180669911:
		          = local3.
		          = <>4__this.
		        <>4__this2.SelectedAbility = <>4__this
		        ProjectM.UI.SelectAbilityTab <>4__this3 = this.<>4__this
		        <>4__this3.SelectedActiveAbilityIndex = 4294967295
		    endif
            
		    ProjectM.UI.SelectAbilityTab <>4__this4 = this.<>4__this
		    ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.VBloodAbilityEntry,ProjectM.UI.VBloodAbilityEntry/Data> upperBasicVBloodAbilityEntryGroup = <>4__this4.UpperBasicVBloodAbilityEntryGroup

		    if (this.selectionGroup == upperBasicVBloodAbilityEntryGroup)
                goto INSN_180669988
            endif

		    upperBasicVBloodAbilityEntryGroup.DeselectEntry()
		    ProjectM.UI.SelectAbilityTab <>4__this5 = this.<>4__this

		    INSN_180669988:
		    ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.VBloodAbilityEntry,ProjectM.UI.VBloodAbilityEntry/Data> lowerBasicVBloodAbilityEntryGroup = <>4__this5.LowerBasicVBloodAbilityEntryGroup

		    if (this.selectionGroup == lowerBasicVBloodAbilityEntryGroup)
                goto INSN_1806699AC
            endif

		    lowerBasicVBloodAbilityEntryGroup.DeselectEntry()
		    ProjectM.UI.SelectAbilityTab <>4__this6 = this.<>4__this

		    INSN_1806699AC:
		    ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.VBloodAbilityEntry,ProjectM.UI.VBloodAbilityEntry/Data> travelVBloodAbilityEntryGroup = <>4__this6.TravelVBloodAbilityEntryGroup

		    if (this.selectionGroup == travelVBloodAbilityEntryGroup)
                goto INSN_1806699D0
            endif

		    travelVBloodAbilityEntryGroup.DeselectEntry()
		    ProjectM.UI.SelectAbilityTab <>4__this7 = this.<>4__this

		    INSN_1806699D0:
		    ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.VBloodAbilityEntry,ProjectM.UI.VBloodAbilityEntry/Data> ultimateVBloodAbilityEntryGroup = <>4__this7.UltimateVBloodAbilityEntryGroup

		    if (this.selectionGroup == ultimateVBloodAbilityEntryGroup)
                goto INSN_1806699F0
            endif

		    ultimateVBloodAbilityEntryGroup.DeselectEntry()

		    INSN_1806699F0:
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityTab/<>c__DisplayClass34_0
	System.Void <SetupAbilityEntries>b__2(System.Int32 index, UnityEngine.EventSystems.PointerEventData evtData)
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.VBloodAbilityEntry,ProjectM.UI.VBloodAbilityEntry/Data> selectionGroup = this.selectionGroup

		System.Boolean boolean = selectionGroup.TryGetEntry()

		if (boolean != False)

		    if ( != 0)
		          = local4.
		          = boolean.
		          = selectionGroup.
		          = boolean.
		          = local4.

		        ProjectM.UI.StunDragData.SetData()
		    endif
            
		    return
		    throw new System.NullReferenceException()


