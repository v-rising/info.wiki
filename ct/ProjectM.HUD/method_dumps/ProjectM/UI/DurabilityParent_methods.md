Type: DurabilityParent


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DurabilityParent
	System.Void StunShared.UI.IInitializeableUI.InitializeUI()
		DurabilityGridSelectionEntry durabilityEntryPrefab = this.DurabilityEntryPrefab
		UnityEngine.UI.GridLayoutGroup durabilityLayout = this.DurabilityLayout
		System.Action`2<DurabilityGridSelectionEntry,DurabilityGridSelectionEntry/Data> action = new System.Action`2<DurabilityGridSelectionEntry,DurabilityGridSelectionEntry/Data>()

		action..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__16_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<DurabilityGridSelectionEntry,DurabilityGridSelectionEntry/Data> gridSelectionGroup = new ProjectM.UI.GridSelectionGroup`2<DurabilityGridSelectionEntry,DurabilityGridSelectionEntry/Data>()
		ulong local6 = 0

		gridSelectionGroup..ctor(durabilityEntryPrefab, durabilityLayout, action, local6, local6, local6) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.DurabilitySelectionGroup = gridSelectionGroup



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DurabilityParent
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DurabilityParent
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__16_0(DurabilityGridSelectionEntry entry, DurabilityGridSelectionEntry/Data data)
		ulong local3 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		UnityEngine.UI.Image icon = entry.Icon
		System.Single single = data.DurabilityColor.g

		icon.set_sprite()
		UnityEngine.UI.Image icon2 = entry.Icon
		System.Single single2 = data.DurabilityColor.g

		icon2.set_color()
		return
		throw new System.NullReferenceException()


