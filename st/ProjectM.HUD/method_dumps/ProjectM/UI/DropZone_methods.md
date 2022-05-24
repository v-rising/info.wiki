Type: DropZone


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DropZone
	System.Void Update()
		ulong local1 = 0

		if (this._Active != local1)
		    ulong local2 = 0

		    System.Boolean boolean = ProjectM.UI.StunDragData.TryGetData<ProjectM.UI.InventoryDragData>(local1, local2) //(T& data, String type)

		    if (boolean != False)
		        ulong local4 = 0

		        System.Single time = UnityEngine.Time.time
		        UnityEngine.Color hoverColor = this.HoverColor
		        UnityEngine.UI.Image background = this.Background
		        UnityEngine.Color _DefaultColor = this._DefaultColor

		        UnityEngine.Color color = UnityEngine.Color.Lerp()

		        background.set_color()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DropZone
	System.Void OnBeginDrag(UnityEngine.EventSystems.PointerEventData eventData)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DropZone
	System.Void OnDrag(UnityEngine.EventSystems.PointerEventData eventData)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DropZone
	System.Void OnDrop(UnityEngine.EventSystems.PointerEventData eventData)
		ulong local2 = 0

		if (eventData.<button>k__BackingField == local2)
		    ulong local3 = 0

		    System.Boolean boolean = ProjectM.UI.StunDragData.TryGetData<ProjectM.UI.InventoryDragData>(local2, local3) //(T& data, String type)

		    if (boolean != False)

		        Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Client_0", True) //(String name, Boolean includeInactive)

		        Unity.Entities.EntityManager entityManager = world.EntityManager

		        ProjectM.EventHelper.TryDropInventoryItem(entityManager, local2, local2) //(EntityManager entityManager, NetworkId inventory, Int32 slotIndex)
		    endif
            
		    UnityEngine.UI.Image background = this.Background
		    UnityEngine.Color _DefaultColor = this._DefaultColor

		    background.color = _DefaultColor
		    this._Active = False
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DropZone
	System.Void OnEndDrag(UnityEngine.EventSystems.PointerEventData eventData)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DropZone
	System.Void OnPointerEnter(UnityEngine.EventSystems.PointerEventData eventData)
		ulong local2 = 0
		ulong local3 = 0

		System.Boolean boolean = ProjectM.UI.StunDragData.TryGetData<ProjectM.UI.InventoryDragData>(local2, local3) //(T& data, String type)

		if (boolean != False)
		    ulong local5 = 0

		    System.Single time = UnityEngine.Time.time
		    this._StartTime = time
		    this._Active = True
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DropZone
	System.Void OnPointerExit(UnityEngine.EventSystems.PointerEventData eventData)
		UnityEngine.UI.Image background = this.Background
		UnityEngine.Color _DefaultColor = this._DefaultColor

		background.color = _DefaultColor
		this._Active = False
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DropZone
	System.Void Disable()
		UnityEngine.UI.Image background = this.Background
		UnityEngine.Color _DefaultColor = this._DefaultColor

		background.color = _DefaultColor
		this._Active = False
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DropZone
	System.Void .ctor()
		ulong local1 = 0
		this.LerpTime = 2
		ulong local2 = 0

		[instruction error - managed method being called is null]
		this._DefaultColor = local1

		base..ctor()
		return


