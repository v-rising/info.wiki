Type: SomeHelperClass


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SomeHelperClass
	static System.Boolean IsPointerOverUIElement(UnityEngine.GameObject gameObject)
		ulong local1 = 0

		UnityEngine.EventSystems.EventSystem current = UnityEngine.EventSystems.EventSystem.current
		UnityEngine.EventSystems.PointerEventData pointerEventData = new UnityEngine.EventSystems.PointerEventData()

		pointerEventData..ctor(current) //(EventSystem eventSystem)

		UnityEngine.Vector3 mousePosition = UnityEngine.Input.mousePosition
		pointerEventData.<position>k__BackingField = 0
		pointerEventData.<position>k__BackingField.y = 0
		System.Collections.Generic.List`1<UnityEngine.EventSystems.RaycastResult> list = new System.Collections.Generic.List`1<UnityEngine.EventSystems.RaycastResult>()

		list..ctor()
		ulong local8 = 0

		UnityEngine.EventSystems.EventSystem current2 = UnityEngine.EventSystems.EventSystem.current

		current2.RaycastAll(pointerEventData, list) //(PointerEventData eventData, List`1 raycastResults)
		ulong local11 = 0
		System.Int32 _size = list._size

		if (local11 < _size)
		    ulong local13 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = list._items
		    T t = _items[local11]

		    System.Boolean boolean = UnityEngine.Object.op_Equality()

		    if (boolean == False)
		        local11 += 1
		        local11 += 72
		    endif
            
		    System.Int64 local18 = 1
		    return local18
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SomeHelperClass
	static System.Boolean IsPointerOverUIElement(System.Collections.Generic.List`1<UnityEngine.EventSystems.RaycastResult> eventSystemRaycastResults, UnityEngine.GameObject gameObject)
		ulong local2 = 0
		System.Int32 _size = eventSystemRaycastResults._size

		if (local2 < _size)
		    ulong local4 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = eventSystemRaycastResults._items
		    T t = _items[local2]

		    System.Boolean boolean = UnityEngine.Object.op_Equality()

		    if (boolean == False)
		        local2 += 1
		        local2 += 72
		    endif
            
		    System.Int64 local9 = 1
		    return local9
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SomeHelperClass
	static System.Collections.Generic.List`1<UnityEngine.EventSystems.RaycastResult> GetEventSystemRaycastResults()
		ulong local0 = 0

		UnityEngine.EventSystems.EventSystem current = UnityEngine.EventSystems.EventSystem.current
		UnityEngine.EventSystems.PointerEventData pointerEventData = new UnityEngine.EventSystems.PointerEventData()

		pointerEventData..ctor(current) //(EventSystem eventSystem)

		UnityEngine.Vector3 mousePosition = UnityEngine.Input.mousePosition
		pointerEventData.<position>k__BackingField = 0
		pointerEventData.<position>k__BackingField.y = 0
		System.Collections.Generic.List`1<UnityEngine.EventSystems.RaycastResult> list = new System.Collections.Generic.List`1<UnityEngine.EventSystems.RaycastResult>()

		list..ctor()
		ulong local7 = 0

		UnityEngine.EventSystems.EventSystem current2 = UnityEngine.EventSystems.EventSystem.current

		current2.RaycastAll(pointerEventData, list) //(PointerEventData eventData, List`1 raycastResults)
		return list
		throw new System.NullReferenceException()


