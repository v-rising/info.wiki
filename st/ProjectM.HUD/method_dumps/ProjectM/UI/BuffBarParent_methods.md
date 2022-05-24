Type: BuffBarParent


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuffBarParent
	System.Void StunShared.UI.IInitializeableUI.InitializeUI()
		BuffBarEntry buffPrefab = this.BuffPrefab
		UnityEngine.UI.GridLayoutGroup buffParent = this.BuffParent
		System.Action`2<BuffBarEntry,BuffBarEntry/Data> action = new System.Action`2<BuffBarEntry,BuffBarEntry/Data>()

		action..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__7_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<BuffBarEntry,BuffBarEntry/Data> gridSelectionGroup = new ProjectM.UI.GridSelectionGroup`2<BuffBarEntry,BuffBarEntry/Data>()
		ulong local5 = 0

		gridSelectionGroup..ctor(buffPrefab, buffParent, action, local5, local5, local5) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.BuffsSelectionGroup = gridSelectionGroup
		BuffBarEntry buffPrefab2 = this.BuffPrefab
		UnityEngine.UI.GridLayoutGroup debuffParent = this.DebuffParent
		System.Action`2<BuffBarEntry,BuffBarEntry/Data> action2 = new System.Action`2<BuffBarEntry,BuffBarEntry/Data>()

		action2..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__7_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<BuffBarEntry,BuffBarEntry/Data> gridSelectionGroup2 = new ProjectM.UI.GridSelectionGroup`2<BuffBarEntry,BuffBarEntry/Data>()

		gridSelectionGroup2..ctor(buffPrefab2, debuffParent, action2, local5, local5, local5) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.DebuffsSelectionGroup = gridSelectionGroup2



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuffBarParent
	System.Void UpdateBuffBar(System.Collections.Generic.List`1<BuffBarEntry/Data> buffs, System.Collections.Generic.List`1<BuffBarEntry/Data> debuffs)
		ProjectM.UI.GridSelectionGroup`2<BuffBarEntry,BuffBarEntry/Data> buffsSelectionGroup = this.BuffsSelectionGroup
		ulong local4 = 0

		buffsSelectionGroup.Refresh(buffs, local4) //(List`1 entries, Boolean selectOnMouseDown)
		ProjectM.UI.GridSelectionGroup`2<BuffBarEntry,BuffBarEntry/Data> debuffsSelectionGroup = this.DebuffsSelectionGroup
		ulong local6 = 0

		debuffsSelectionGroup.Refresh(debuffs, local6) //(List`1 entries, Boolean selectOnMouseDown)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuffBarParent
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuffBarParent
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__7_0(BuffBarEntry entry, BuffBarEntry/Data data)
		UnityEngine.Sprite icon = data.Icon

		BuffBarEntry.RefreshData()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuffBarParent
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__7_1(BuffBarEntry entry, BuffBarEntry/Data data)
		UnityEngine.Sprite icon = data.Icon

		BuffBarEntry.RefreshData()
		return


