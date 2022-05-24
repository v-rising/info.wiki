Type: CastleDestroyDataAsset


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleDestroyDataAsset
	System.Int32 get_GuidHash()
		System.String _Guid = this._Guid

		System.Object object = _Guid.Clone()
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleDestroyDataAsset
	ProjectM.PrefabGUID GetPrefabGUID()
		System.String _Guid = this._Guid

		System.Object object = _Guid.Clone()
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleDestroyDataAsset
	System.Void Convert(Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		Unity.Entities.Entity entity = conversionSystem.CreateAdditionalEntity(this) //(Object uobject)

		System.Boolean boolean = conversionSystem.AddComponent<Unity.Entities.Prefab>(entity) //(Entity entity)
		System.String _Guid = this._Guid

		System.Int32 hashCode = _Guid.GetHashCode()

		System.Boolean boolean2 = _Guid.AddComponentData<ProjectM.CastleDestroyData>()

		Unity.Entities.DynamicBuffer`1<ProjectM.CastleDestroyRequirementBuffer> dynamicBuffer = _Guid.AddBuffer<ProjectM.CastleDestroyRequirementBuffer>(entity) //(Entity entity)
		ulong local12 = 0
		ulong local13 = 0
		System.Collections.Generic.List`1<ProjectM.CastleDestroyDataAsset/CastleDestroyRequirement> itemCost = this.ItemCost
		System.Int32 32 = 32

		while (local13 < )
		    ulong local15 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		    System.Boolean isReferenceSet = local15.IsReferenceSet

		    if (isReferenceSet != False)
		        System.Collections.Generic.List`1<ProjectM.CastleDestroyDataAsset/CastleDestroyRequirement> itemCost2 = this.ItemCost
		        ulong local20 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        System.Collections.Generic.List`1<ProjectM.CastleDestroyDataAsset/CastleDestroyRequirement> itemCost3 = this.ItemCost
		        ulong local23 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        ulong local25 = 0

		        [instruction error - managed method being called is null]

		        System.Int32 int32 = local23.Add(local25) //(T elem)
		    endif
            
		    System.Collections.Generic.List`1<ProjectM.CastleDestroyDataAsset/CastleDestroyRequirement> itemCost4 = this.ItemCost
		    local12 += 1
		     += 16
		    local13 = local12
		endwhile
        
		System.Collections.Generic.List`1<ProjectM.SharedItemRequirementAsset> sharedItemCost = this.SharedItemCost

		if (sharedItemCost == 0)
            goto INSN_1849A8265
        endif
		ulong local29 = 0
		System.Int64 local30 = 32
		ulong local31 = 0

		if (local31 < )
		    ulong local32 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = sharedItemCost._items
		     local34 = _items[local30]

		    System.Boolean boolean3 = UnityEngine.Object.op_Equality()

		    if (boolean3 == False)
		        System.Collections.Generic.List`1<ProjectM.SharedItemRequirementAsset> sharedItemCost2 = this.SharedItemCost
		        ulong local39 = 0
		        System.Int32 32 = 32
		          = boolean3.
		          = .

		        if (local39 < sharedItemCost2)
		            ulong local40 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		              = .
		            ulong local41 = 0

		            [instruction error - managed method being called is null]

		            System.Int32 int322 = local40.Add(local41) //(T elem)
		            local39 += 1
		             += 16
		        endwhile
                
		        goto INSN_1849A8398
                
		    endif
            
		    System.Collections.Generic.List`1<ProjectM.SharedItemRequirementAsset> sharedItemCost3 = this.SharedItemCost
		    local29 += 1
		    local30 += 8
		    local31 = local29

		    if (sharedItemCost3 == 0)
		    endwhile
            
		    goto INSN_1849A8265
            
		else
		    System.String _Guid2 = this._Guid

		    [instruction error - managed method being called is null]

		    if (sharedItemCost != 0)

		        [instruction error - managed method being called is null]
		    else

		        ProjectM.AssetGuid assetGuid = ProjectM.AssetGuid.FromString(_Guid2) //(String hexString)
		    endif
            
		    System.String _Guid3 = this._Guid

		    System.Int32 hashCode2 = _Guid3.GetHashCode()

		    System.String name = base.name

		    GameDataConversionUtilities.RegisterPrefab()
		    System.String _Guid4 = this._Guid

		    System.Int32 hashCode3 = _Guid4.GetHashCode()

		    System.Boolean boolean4 = _Guid4.AddComponentData<ProjectM.PrefabGUID>()

		    GameDataConversionUtilities.RegisterDataEvent<ProjectM.CastleDestroyData>()
		    return
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleDestroyDataAsset
	System.Void OnBeforeSerialize()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleDestroyDataAsset
	System.Void OnAfterDeserialize()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleDestroyDataAsset
	System.Void .ctor()

		base..ctor()
		return


