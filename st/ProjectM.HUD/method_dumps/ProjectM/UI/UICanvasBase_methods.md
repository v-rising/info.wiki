Type: UICanvasBase


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UICanvasBase
	System.Void Awake()
		UnityEngine.EventSystems.EventSystem eventSystemPrefab = this.EventSystemPrefab

		StunShared.UI.UIHelper.SpawnEventSystemIfNotExists(eventSystemPrefab) //(EventSystem eventSystemPrefab)
		System.Collections.Generic.List`1<ProjectM.UI.HUDElementComponent> list = new System.Collections.Generic.List`1<ProjectM.UI.HUDElementComponent>()

		list..ctor(10) //(Int32 capacity)
		this.HUDElementComponents = list



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UICanvasBase
	System.Void .ctor()

		base..ctor()
		return


