Type: ExternalInventoryComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.ExternalInventoryComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		ulong local5 = 0

		if (this.RestrictedCategory == local4)
		    ProjectM.PrefabGuidComponent restrictedType = this.RestrictedType
		    ulong local8 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(restrictedType, local8) //(Object x, Object y)

		    if (boolean == False)
                goto INSN_18225C7CA
            endif
		endif
        

		Unity.Entities.DynamicBuffer`1<ProjectM.Restricted_InventoryBuffer> dynamicBuffer = .AddBuffer<ProjectM.Restricted_InventoryBuffer>()

		if (this.Slots <= local5)
            goto INSN_18225C7CA
        endif
		System.Int64 restrictedCategory = this.RestrictedCategory
		ProjectM.PrefabGuidComponent restrictedType2 = this.RestrictedType
		ulong local15 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(restrictedType2, local15) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_18225C797
        endif
		ProjectM.PrefabGuidComponent restrictedType3 = this.RestrictedType

		System.Int32 guidHash = restrictedType3.GuidHash

		INSN_18225C797:

		System.Int32 int32 = .Add(local5) //(T elem)
		local5 += 1

		INSN_18225C7CA:
		ProjectM.WeakAssetReference`1<ProjectM.InventoryComponent> externalInventoryEntity = this.ExternalInventoryEntity

		ProjectM.PrefabGUID prefabGUID = externalInventoryEntity.GetPrefabGUID()
		System.Collections.Generic.List`1<ProjectM.InventoryItem_Editor> startInventoryItems = this.StartInventoryItems
		System.Int32 local26 = prefabGUID.GuidHash

		ProjectM.ExternalInventoryComponent.DoConvert()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ExternalInventoryComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.InventoryOwner>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ExternalInventoryComponent
	static System.Void DoConvert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, System.Int32 slots, ProjectM.PrefabGUID externalInventoryPrefabGuid, System.Collections.Generic.List`1<ProjectM.InventoryItem_Editor> startInventoryItems)
		System.Int32 local5 = externalInventoryPrefabGuid.GuidHash
		ulong local6 = 0
		ulong local7 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.InventoryOwner>()

		if (constant14 != 0)

		    Unity.Entities.DynamicBuffer`1<ProjectM.StartItemBuffer> dynamicBuffer = .AddBuffer<ProjectM.StartItemBuffer>()
		    System.Int32 32 = 32

		    if (local7 < dynamicBuffer)
		        ulong local11 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        if (dynamicBuffer > 0)
		            ulong local12 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()

		            System.Int32 count = local12.Count
		            ulong local15 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()

		            System.Int32 int32 = .Add()
		            local7 += 1
		             += 16
		        endif
                

		        UnityEngine.Debug.LogWarning("Trying to add zero (0) stacks of item to InventoryBuffer via StartTimes! Skipping!") //(Object message)
		        local7 += 1
		         += 16
		    endif
            
		    ulong local18 = 0

		    System.Boolean boolean2 = .AddComponentData<ProjectM.InventoryStartItems>(entity, local18) //(Entity entity, T componentData)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ExternalInventoryComponent
	System.Void .ctor()
		this.Slots = 20

		base..ctor()
		return


