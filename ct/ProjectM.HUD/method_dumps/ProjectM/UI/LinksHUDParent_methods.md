Type: LinksHUDParent


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.LinksHUDParent
	System.Void StunShared.UI.IInitializeableUI.InitializeUI()
		ProjectM.UI.LinksHUDElement linkElementPrefab = this.LinkElementPrefab
		UnityEngine.UI.GridLayoutGroup linkElementParent = this.LinkElementParent
		System.Action`2<ProjectM.UI.LinksHUDElement,ProjectM.UI.LinksHUDElement/Data> action = new System.Action`2<ProjectM.UI.LinksHUDElement,ProjectM.UI.LinksHUDElement/Data>()
		ulong local4 = 0

		action..ctor(local4, {'RefreshData' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.LinksHUDElement,ProjectM.UI.LinksHUDElement/Data> gridSelectionGroup = new ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.LinksHUDElement,ProjectM.UI.LinksHUDElement/Data>()
		ulong local7 = 0

		gridSelectionGroup..ctor(linkElementPrefab, linkElementParent, action, local7, local7, local7) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.LinkElementSelectionGroup = gridSelectionGroup



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.LinksHUDParent
	System.Void .ctor()

		base..ctor()
		return


