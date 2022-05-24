Type: HUDElementComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDElementComponent
	System.Void UpdateVisibility(ProjectM.UI.HUDElementType hiddenElements)
		ProjectM.UI.HUDElementType elementType = this.ElementType
		ulong local3 = 0
		UnityEngine.GameObject[] hideObjects = this.HideObjects

		while (local3 < hideObjects.Length)
		    System.Boolean local5 = elementType == 0
		    UnityEngine.GameObject gameObject = hideObjects[local3]

		    StunShared.UI.UIHelper.SetActive(gameObject, local5) //(GameObject gameObject, Boolean isActive)
		    UnityEngine.GameObject[] hideObjects2 = this.HideObjects
		    local3 += 1
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDElementComponent
	System.Void Awake()

		ProjectM.UI.UICanvasBase componentInParent = base.GetComponentInParent<ProjectM.UI.UICanvasBase>()
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(componentInParent, local3) //(Object x, Object y)

		if (boolean == False)
		    System.Collections.Generic.List`1<ProjectM.UI.HUDElementComponent> hUDElementComponents = componentInParent.HUDElementComponents

		    hUDElementComponents.Add(this) //(T item)
		    return
		endif
        

		System.String string = System.String.Format("Failed registering {0} to UICanvasBase. It is not a descendant of it.", this) //(String format, Object arg0)

		UnityEngine.Debug.LogError(string) //(Object message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDElementComponent
	System.Void .ctor()

		base..ctor()
		return


