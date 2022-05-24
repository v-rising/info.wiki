Type: InteractHUDParent


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InteractHUDParent
	System.Void ToggleAvailable(System.Boolean available, System.Single itemLevel, System.Boolean isRelic)
		ProjectM.UI.ItemLevelRaritySettings itemLevelRaritySettings = this.ItemLevelRaritySettings
		System.Collections.Generic.List`1<UnityEngine.Color> itemRarityColors = itemLevelRaritySettings.ItemRarityColors
		System.Int32 _size = itemRarityColors._size
		System.Single local7 = itemLevel / 100
		ulong local8 = 0

		if ( == local8)

		    if (_size == 1)
                goto INSN_1823F1086
            endif
		else

		    if (_size == 1)

		        if (_size == 1)
                    goto INSN_1823F1086
                endif
		    else
		    endif
            

		    if (available == False)
                goto INSN_1823F10CC
            endif
		    ProjectM.UI.ItemLevelRaritySettings itemLevelRaritySettings2 = this.ItemLevelRaritySettings
		    System.Collections.Generic.List`1<UnityEngine.Color> itemRarityColors2 = itemLevelRaritySettings2.ItemRarityColors
		    ulong local11 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    local11 += 2
		    local11 += local11

		    INSN_1823F10CC:

		    [instruction error - managed method being called is null]

		    if (isRelic == False)
                goto INSN_1823F111E
            endif
		    ProjectM.UI.ItemLevelRaritySettings itemLevelRaritySettings3 = this.ItemLevelRaritySettings
		    System.Collections.Generic.List`1<UnityEngine.Color> itemRarityColors3 = itemLevelRaritySettings3.ItemRarityColors
		    System.Int32 _size2 = itemRarityColors3._size
		    System.Int32 local17 = _size2 - 1
		    ulong local18 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    System.Int32 local20 = _size2 + 1
		    local20 += local20

		    INSN_1823F111E:
		    UnityEngine.UI.Image interactBackgroundImage = this.InteractBackgroundImage

		    if (available == False)
                goto INSN_1823F1135
            endif

		    UnityEngine.Color white = UnityEngine.Color.white

		    INSN_1823F1135:

		    [instruction error - managed method being called is null]

		    interactBackgroundImage.set_color()
		    LocalizedText interactNameText = this.InteractNameText

		    interactNameText.SetColor()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InteractHUDParent
	System.Void .ctor()

		base..ctor()
		return


