Type: DragAndDropViewMapperSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DragAndDropViewMapperSystem
	System.Void OnCreate()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DragAndDropViewMapperSystem
	System.Void OnDestroy()
		ProjectM.UI.DragAndDropView _Parent = this._Parent
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_Parent, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.DragAndDropView _Parent2 = this._Parent

		    UnityEngine.GameObject gameObject = _Parent2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DragAndDropViewMapperSystem
	System.Void OnUpdate()
		ProjectM.UI.DragAndDropView _Parent = this._Parent
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_Parent, local6) //(Object x, Object y)

		if (boolean != False)

		    Unity.Entities.EntityQueryBuilder entities = .Entities
		    System.Int32 112 = 112
		      = entities.
		      = entities.
		      = entities.
		      = entities.

		    ..ctor(this, {'<OnUpdate>b__3_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    .ForEach<ProjectM.UI.UICanvasBase>()
		    ProjectM.UI.DragAndDropView _Parent2 = this._Parent
		    ulong local22 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(_Parent2, local22) //(Object x, Object y)

		    if (boolean2 != False)
                goto INSN_182B7EA4E
            endif
		endif
        

		System.Boolean boolean3 = ProjectM.UI.StunDragData.TryGetIcon()

		if (boolean3 == False)
            goto INSN_182B7EA21
        endif

		UnityEngine.Vector3 mousePosition = UnityEngine.Input.mousePosition
		ProjectM.UI.DragAndDropView _Parent3 = this._Parent
		System.Single single = mousePosition.z
		UnityEngine.UI.Image dragAndDropImage = _Parent3.DragAndDropImage

		UnityEngine.Transform transform = dragAndDropImage.transform

		transform.set_position()
		ProjectM.UI.DragAndDropView _Parent4 = this._Parent
		UnityEngine.UI.Image dragAndDropImage2 = _Parent4.DragAndDropImage

		StunShared.UI.UIHelper.SetSprite()

		INSN_182B7EA21:
		ProjectM.UI.DragAndDropView _Parent5 = this._Parent
		UnityEngine.UI.Image dragAndDropImage3 = _Parent5.DragAndDropImage

		UnityEngine.GameObject gameObject = dragAndDropImage3.gameObject
		ulong local42 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local42) //(GameObject gameObject, Boolean isActive)
		ulong local43 = 0

		ProjectM.UI.StunDragData.ResetConsumeIcon()

		INSN_182B7EA4E:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DragAndDropViewMapperSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DragAndDropViewMapperSystem
	System.Void <OnUpdate>b__3_0(Unity.Entities.Entity entity, ProjectM.UI.UICanvasBase canvasBase)
		UnityEngine.RectTransform hUDDragAndDropParent = canvasBase.HUDDragAndDropParent
		ProjectM.UI.DragAndDropView dragAndDropParent = canvasBase.DragAndDropParent

		ProjectM.UI.DragAndDropView dragAndDropView = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.DragAndDropView>(dragAndDropParent, hUDDragAndDropParent) //(T prefab, RectTransform anchor)
		this._Parent = dragAndDropView
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DragAndDropViewMapperSystem
	System.Void OnCreateForCompiler()

		this.OnCreate()
		return


