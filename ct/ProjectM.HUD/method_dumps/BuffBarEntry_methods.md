Type: BuffBarEntry


	Generated Pseudocode:

	Declaring Type: BuffBarEntry
	static System.Void RefreshData(BuffBarEntry entry, BuffBarEntry/Data data, ProjectM.UI.GridSelectionGroup`2<BuffBarEntry,BuffBarEntry/Data> parent)
		entry.Entity = 
		UnityEngine.UI.Image icon = entry.Icon

		icon.set_sprite()
		UnityEngine.UI.Image background = entry.Background
		entry.PrefabGUID = 

		if ( != 0)
		else
		endif
        

		background.set_color()
		LocalizedText timeLeft = entry.TimeLeft

		UnityEngine.GameObject gameObject = timeLeft.gameObject
		ulong local14 = 0
		ulong local15 = 0

		if (constant12 <= local14)
            goto INSN_181CB9261
        endif
		System.Single single = data.Age

		INSN_181CB9261:

		StunShared.UI.UIHelper.SetActive(gameObject, local15) //(GameObject gameObject, Boolean isActive)
		UnityEngine.UI.Image progress = entry.Progress

		UnityEngine.GameObject gameObject2 = progress.gameObject
		ulong local22 = 0

		if (constant15 <= local14)
            goto INSN_181CB92BF
        endif
		System.Single single2 = data.Age

		INSN_181CB92BF:

		StunShared.UI.UIHelper.SetActive(gameObject2, local22) //(GameObject gameObject, Boolean isActive)

		if (constant17 <= local14)
            goto INSN_181CB93ED
        endif
		System.Single single3 = data.Age

		if (single3 <= local14)
            goto INSN_181CB93ED
        endif
		ProjectM.UI.LocalizationTimeKeys timeKeys = entry.TimeKeys

		StunLocalization.LocalizedString localizedString = gameObject2.BuildTimeString()
		LocalizedText timeLeft2 = entry.TimeLeft

		timeLeft2.Set()
		UnityEngine.UI.Image progress2 = entry.Progress

		progress2.set_fillAmount()

		INSN_181CB93ED:
		LocalizedText stacks = entry.Stacks

		UnityEngine.GameObject gameObject3 = stacks.gameObject
		System.Boolean local42 =  > 1

		StunShared.UI.UIHelper.SetActive(gameObject3, local42) //(GameObject gameObject, Boolean isActive)

		if ( <= 1)
            goto INSN_181CB9451
        endif
		LocalizedText stacks2 = entry.Stacks

		System.String string = .ToString()

		stacks2.ForceSet(string) //(String text)

		INSN_181CB9451:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: BuffBarEntry
	System.Void .ctor()

		base..ctor()
		return


