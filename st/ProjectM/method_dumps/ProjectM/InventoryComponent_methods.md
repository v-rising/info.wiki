Type: InventoryComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		ulong local5 = 0

		if (this.RestrictedCategory == local4)
		    ProjectM.PrefabGuidComponent restrictedType = this.RestrictedType
		    ulong local8 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(restrictedType, local8) //(Object x, Object y)

		    if (boolean == False)
                goto INSN_184AD8606
            endif
		endif
        

		Unity.Entities.DynamicBuffer`1<ProjectM.Restricted_InventoryBuffer> dynamicBuffer = .AddBuffer<ProjectM.Restricted_InventoryBuffer>()

		if (this.Slots <= local5)
            goto INSN_184AD8606
        endif
		System.Int64 restrictedCategory = this.RestrictedCategory
		ProjectM.PrefabGuidComponent restrictedType2 = this.RestrictedType
		ulong local15 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(restrictedType2, local15) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_184AD85D3
        endif
		ProjectM.PrefabGuidComponent restrictedType3 = this.RestrictedType

		System.Int32 guidHash = restrictedType3.GuidHash

		INSN_184AD85D3:

		System.Int32 int32 = .Add(local5) //(T elem)
		local5 += 1

		INSN_184AD8606:

		ProjectM.InventoryComponent.DoConvert()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryComponent
	static System.Void DoConvert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, System.Int32 slots, System.Collections.Generic.List`1<ProjectM.InventoryItem_Editor> startInventoryItems)
		ulong local5 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.InventoryOwner>()

		ProjectM.InventoryUtilitiesServer.InstantiateInventory()

		if (startInventoryItems != 0)

		    if ( > 0)

		        Unity.Entities.DynamicBuffer`1<ProjectM.StartItemBuffer> dynamicBuffer = .AddBuffer<ProjectM.StartItemBuffer>()
		        ulong local9 = 0
		        System.Int32 32 = 32
		        System.Int32 _size = startInventoryItems._size

		        if (local9 < _size)
		            ulong local12 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()

		            if (_size > 0)
		                ulong local14 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                T[] _items = startInventoryItems._items

		                System.Int32 count = _items.Count
		                ulong local18 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()

		                System.Int32 int32 = .Add()
		                local9 += 1
		                 += 16
		            endif
                    

		            UnityEngine.Debug.LogWarning("Trying to add zero (0) stacks of item to InventoryBuffer via StartTimes! Skipping!") //(Object message)
		            local9 += 1
		             += 16
		        endif
                
		        ulong local22 = 0

		        System.Boolean boolean2 = .AddComponentData<ProjectM.InventoryStartItems>(entity, local22) //(Entity entity, T componentData)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryComponent
	System.Void .ctor()
		this.Slots = 20

		base..ctor()
		return


