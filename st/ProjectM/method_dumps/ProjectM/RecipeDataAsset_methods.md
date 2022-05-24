Type: RecipeDataAsset


	Generated Pseudocode:

	Declaring Type: ProjectM.RecipeDataAsset
	System.Int32 get_GuidHash()
		System.String _Guid = this._Guid

		System.Object object = _Guid.Clone()
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RecipeDataAsset
	ProjectM.PrefabGUID GetPrefabGUID()
		System.String _Guid = this._Guid

		System.Object object = _Guid.Clone()
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RecipeDataAsset
	System.Void Convert(Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		Unity.Entities.Entity entity = conversionSystem.CreateAdditionalEntity(this) //(Object uobject)

		System.Boolean boolean = .AddComponent<Unity.Entities.Prefab>(entity) //(Entity entity)
		System.String _Guid = this._Guid

		System.Int32 hashCode = _Guid.GetHashCode()
		ProjectM.BasicTimerSettings craftDurationTimer = this.CraftDurationTimer
		System.Single time = craftDurationTimer.Time
		System.Int32 hudSortingOrder = this.HudSortingOrder
		System.Boolean alwaysUnlocked = this.AlwaysUnlocked

		System.Boolean boolean2 = .AddComponentData<ProjectM.RecipeData>()
		ProjectM.RecipeDataAsset[] skins = this.Skins

		if (skins != 0)

		    if (skins.Length != local3)

		        Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionDependencyElement> dynamicBuffer = .AddBuffer<ProjectM.ProgressionDependencyElement>()
		        ProjectM.RecipeDataAsset[] skins2 = this.Skins
		        System.Func`2<ProjectM.RecipeDataAsset,System.Boolean> <>9__20_0 = ProjectM.RecipeDataAsset/<>c.<>9__20_0

		        if (<>9__20_0 == 0)
		            ProjectM.RecipeDataAsset/<>c <>c = ProjectM.RecipeDataAsset/<>c.<>9
		            System.Func`2<ProjectM.RecipeDataAsset,System.Boolean> func = new System.Func`2<ProjectM.RecipeDataAsset,System.Boolean>()

		            func..ctor(<>c, {'<Convert>b__20_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		             += 8
		            ProjectM.RecipeDataAsset/<>c.<>9 = func
		        endif
                

		        System.Collections.Generic.IEnumerable`1<ProjectM.RecipeDataAsset> iEnumerable = System.Linq.Enumerable.Where<ProjectM.RecipeDataAsset>(skins2, <>9__20_0) //(IEnumerable`1 source, Func`2 predicate)
		        ulong local24 = 0

		        if (iEnumerable == 0)
                    goto INSN_1849FD1A6
                endif

		        if (local24 < local26)
		            local24 += local24

		            if (local24 == local26)
                        goto INSN_1849FD18F
                    endif
		            local24 += 1
		        endif
                
		          = iEnumerable.
		          = iEnumerable.

		        [instruction error - managed method being called is null]

		        System.Int32 int32 = .Add()
		    endwhile
            
		    goto INSN_1849FDB60
            
		     += constant87
		    int32 += 312
		    int32 += constant83

		    INSN_1849FD1A6:

		    if (iEnumerable == 0)
                goto INSN_1849FD1F9
            endif

		    INSN_1849FD1F9:

		    if (local29 != 0)
                goto INSN_1849FDB66
            endif
		endif
        
		ProjectM.Shared.UserContentFlags requiresUserContentFlags = this.RequiresUserContentFlags

		if (requiresUserContentFlags == 0)
            goto INSN_1849FD223
        endif

		System.Boolean boolean3 = .AddComponentData<ProjectM.ProgressionUserContentDependency>()

		INSN_1849FD223:

		Unity.Entities.DynamicBuffer`1<ProjectM.RecipeOutputBuffer> dynamicBuffer2 = .AddBuffer<ProjectM.RecipeOutputBuffer>()
		System.Collections.Generic.List`1<ProjectM.RecipeDataAsset/RecipeOutputItemEntry> outputItems = this.OutputItems
		System.Int64 local37 = 32

		while (local3 < )
		    ulong local38 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		    System.Boolean isReferenceSet = local38.IsReferenceSet

		    if (isReferenceSet != False)
		        System.Collections.Generic.List`1<ProjectM.RecipeDataAsset/RecipeOutputItemEntry> outputItems2 = this.OutputItems
		        ulong local43 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        System.Collections.Generic.List`1<ProjectM.RecipeDataAsset/RecipeOutputItemEntry> outputItems3 = this.OutputItems
		        ulong local46 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = outputItems3._items

		        [instruction error - managed method being called is null]

		        System.Int32 int322 = .Add()
		    endif
            
		    local3 += 1
		    local37 += 16
		    System.Collections.Generic.List`1<ProjectM.RecipeDataAsset/RecipeOutputItemEntry> outputItems4 = this.OutputItems
		endwhile
        

		Unity.Entities.DynamicBuffer`1<ProjectM.RecipeOutputUnitBuffer> dynamicBuffer3 = .AddBuffer<ProjectM.RecipeOutputUnitBuffer>()
		ulong local53 = 0
		ulong local54 = 0
		System.Collections.Generic.List`1<ProjectM.RecipeDataAsset/RecipeOutputUnitEntry> outputUnits = this.OutputUnits
		System.Int32 32 = 32

		while (local54 < )
		    ulong local56 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		    System.Boolean isReferenceSet2 = local56.IsReferenceSet

		    if (isReferenceSet2 != False)
		        System.Collections.Generic.List`1<ProjectM.RecipeDataAsset/RecipeOutputUnitEntry> outputUnits2 = this.OutputUnits
		        ulong local61 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        System.Collections.Generic.List`1<ProjectM.RecipeDataAsset/RecipeOutputUnitEntry> outputUnits3 = this.OutputUnits
		        ulong local64 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items2 = outputUnits3._items

		        [instruction error - managed method being called is null]

		        System.Int32 int323 = .Add()
		    endif
            
		    local53 += 1
		     += 16
		    local54 = local53
		    System.Collections.Generic.List`1<ProjectM.RecipeDataAsset/RecipeOutputUnitEntry> outputUnits4 = this.OutputUnits
		endwhile
        
		System.Collections.Generic.List`1<ProjectM.SharedItemRequirementAsset> sharedRepairCost = this.SharedRepairCost

		if (sharedRepairCost == 0)
            goto INSN_1849FD486
        endif

		INSN_1849FD486:
		System.Collections.Generic.List`1<ProjectM.RecipeDataAsset/RecipeRequirement> repairItemCost = this.RepairItemCost

		if (repairItemCost == 0)
            goto INSN_1849FD6C2
        endif

		if ( <= 0)
            goto INSN_1849FD6C2
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.ItemRepairBuffer> dynamicBuffer4 = .AddBuffer<ProjectM.ItemRepairBuffer>()
		System.Collections.Generic.List`1<ProjectM.SharedItemRequirementAsset> sharedRepairCost2 = this.SharedRepairCost

		if (sharedRepairCost2 == 0)
            goto INSN_1849FD629
        endif
		ulong local74 = 0
		ulong local75 = 0
		System.Int64 local76 = 32

		while (local75 < )
		    ulong local77 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items3 = sharedRepairCost2._items
		     local79 = _items3[local76]

		    System.Boolean boolean4 = UnityEngine.Object.op_Equality()

		    if (boolean4 == False)
		        System.Collections.Generic.List`1<ProjectM.SharedItemRequirementAsset> sharedRepairCost3 = this.SharedRepairCost
		        ulong local84 = 0
		        System.Int32 32 = 32
		          = boolean4.
		          = .

		        if (local84 < sharedRepairCost3)
		            ulong local85 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		              = .

		            [instruction error - managed method being called is null]

		            System.Int32 int324 = .Add(boolean4) //(T elem)
		            local84 += 1
		             += 16
		        endwhile
                
		        goto INSN_1849FDBD7
                
		    endif
            
		    local74 += 1
		    local76 += 8
		    local75 = local74
		    System.Collections.Generic.List`1<ProjectM.SharedItemRequirementAsset> sharedRepairCost4 = this.SharedRepairCost
		endwhile
        
		ulong local89 = 0
		ulong local90 = 0
		System.Collections.Generic.List`1<ProjectM.RecipeDataAsset/RecipeRequirement> repairItemCost2 = this.RepairItemCost
		System.Int32 32 = 32

		while (local90 < )
		    ulong local92 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items4 = repairItemCost2._items

		    [instruction error - managed method being called is null]

		    System.Int32 int325 = .Add()
		    local89 += 1
		     += 16
		    local90 = local89
		    System.Collections.Generic.List`1<ProjectM.RecipeDataAsset/RecipeRequirement> repairItemCost3 = this.RepairItemCost
		endwhile
        

		Unity.Entities.DynamicBuffer`1<ProjectM.RecipeRequirementBuffer> dynamicBuffer5 = .AddBuffer<ProjectM.RecipeRequirementBuffer>()
		ulong local101 = 0
		ulong local102 = 0
		System.Collections.Generic.List`1<ProjectM.RecipeDataAsset/RecipeRequirement> itemCost = this.ItemCost
		System.Int32 32 = 32

		while (local102 < )
		    ulong local104 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		    System.Boolean isReferenceSet3 = local104.IsReferenceSet

		    if (isReferenceSet3 != False)
		        System.Collections.Generic.List`1<ProjectM.RecipeDataAsset/RecipeRequirement> itemCost2 = this.ItemCost
		        ulong local109 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        System.Collections.Generic.List`1<ProjectM.RecipeDataAsset/RecipeRequirement> itemCost3 = this.ItemCost
		        ulong local112 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items5 = itemCost3._items

		        [instruction error - managed method being called is null]

		        System.Int32 int326 = .Add()
		    endif
            
		    local101 += 1
		     += 16
		    local102 = local101
		    System.Collections.Generic.List`1<ProjectM.RecipeDataAsset/RecipeRequirement> itemCost4 = this.ItemCost
		endwhile
        
		System.Collections.Generic.List`1<ProjectM.SharedItemRequirementAsset> sharedItemCost = this.SharedItemCost

		if (sharedItemCost == 0)
            goto INSN_1849FD949
        endif
		ulong local118 = 0
		ulong local119 = 0
		System.Int64 local120 = 32

		while (local119 < )
		    ulong local121 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items6 = sharedItemCost._items
		     local123 = _items6[local120]

		    System.Boolean boolean5 = UnityEngine.Object.op_Equality()

		    if (boolean5 == False)
		        System.Collections.Generic.List`1<ProjectM.SharedItemRequirementAsset> sharedItemCost2 = this.SharedItemCost
		        ulong local128 = 0
		        System.Int32 32 = 32
		          = boolean5.
		          = .

		        if (local128 < sharedItemCost2)
		            ulong local129 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		              = .

		            [instruction error - managed method being called is null]

		            System.Int32 int327 = .Add(boolean5) //(T elem)
		            local128 += 1
		             += 16
		        endwhile
                
		        goto INSN_1849FDC37
                
		    endif
            
		    local118 += 1
		    local120 += 8
		    local119 = local118
		    System.Collections.Generic.List`1<ProjectM.SharedItemRequirementAsset> sharedItemCost3 = this.SharedItemCost
		endwhile
        

		System.Int32 length = .Length

		ProjectM.RecipeRequirementBuffer item = .Item
		System.Int32 local135 = length - 1
		length = local135

		ProjectM.RecipeRequirementBuffer item2 = .Item
		ProjectM.PrefabGUID local138 = item2.Guid
		ProjectM.PrefabGUID local139 = item.Guid

		[instruction error - managed method being called is null]

		if (item2 != 0)
            goto INSN_1849FD9D4
        endif

		INSN_1849FD9D4:

		.set_Item(local135, item2) //(Int32 index, T value)
		local135 = length

		.RemoveAt(local135) //(Int32 index)
		length = local135
		System.String _Guid2 = this._Guid

		[instruction error - managed method being called is null]

		if (item2 == 0)
            goto INSN_1849FDA39
        endif

		[instruction error - managed method being called is null]

		INSN_1849FDA39:

		ProjectM.AssetGuid assetGuid = ProjectM.AssetGuid.FromString()
		System.String _Guid3 = this._Guid

		System.Int32 hashCode2 = _Guid3.GetHashCode()

		System.String name = base.name

		GameDataConversionUtilities.RegisterPrefab()
		System.String _Guid4 = this._Guid

		System.Int32 hashCode3 = _Guid4.GetHashCode()

		System.Boolean boolean6 = .AddComponentData<ProjectM.PrefabGUID>()

		GameDataConversionUtilities.RegisterDataEvent<ProjectM.RecipeData>()
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1849FDB60:
		throw new System.NullReferenceException()

		INSN_1849FDB66:



	Generated Pseudocode:

	Declaring Type: ProjectM.RecipeDataAsset
	System.Void AddToRuntimeBuffer(Unity.Entities.DynamicBuffer`1<ProjectM.WorkstationRecipesBuffer> buffer)
		ulong local3 = 0
		System.String _Guid = this._Guid

		System.Int32 hashCode = _Guid.GetHashCode()

		System.Int32 int32 = buffer.Add()
		ProjectM.RecipeDataAsset[] skins = this.Skins

		if (skins != 0)
		    System.Func`2<ProjectM.RecipeDataAsset,System.Boolean> <>9__21_0 = ProjectM.RecipeDataAsset/<>c.<>9__21_0

		    if (<>9__21_0 == 0)
		        ProjectM.RecipeDataAsset/<>c <>c = ProjectM.RecipeDataAsset/<>c.<>9
		        System.Func`2<ProjectM.RecipeDataAsset,System.Boolean> func = new System.Func`2<ProjectM.RecipeDataAsset,System.Boolean>()

		        func..ctor(<>c, {'<AddToRuntimeBuffer>b__21_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		         += 16
		        ProjectM.RecipeDataAsset/<>c.<>9 = func
		    endif
            

		    System.Collections.Generic.IEnumerable`1<ProjectM.RecipeDataAsset> iEnumerable = System.Linq.Enumerable.Where<ProjectM.RecipeDataAsset>(skins, <>9__21_0) //(IEnumerable`1 source, Func`2 predicate)

		    if (iEnumerable == 0)
                goto INSN_1849FC891
            endif

		    if (local3 < local14)
		        local3 += local3

		        if (local3 == local14)
                    goto INSN_1849FC87A
                endif
		        local3 += 1
		    endif
            
		      = local3.
		      = local3.

		    [instruction error - managed method being called is null]

		    System.Int32 int322 = buffer.Add()
		endwhile
        
		goto INSN_1849FC8E2
        
		 += constant46
		int322 += 312
		int322 += constant42

		INSN_1849FC891:

		if (iEnumerable == 0)
            goto INSN_1849FC8BE
        endif

		INSN_1849FC8BE:

		if (local17 != 0)
            goto INSN_1849FC8E8
        endif
		endif
    
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1849FC8E2:
		throw new System.NullReferenceException()

		INSN_1849FC8E8:



	Generated Pseudocode:

	Declaring Type: ProjectM.RecipeDataAsset
	System.Void AddToRuntimeBuffer(Unity.Entities.DynamicBuffer`1<ProjectM.RefinementstationRecipesBuffer> buffer)
		ulong local3 = 0
		System.String _Guid = this._Guid

		System.Int32 hashCode = _Guid.GetHashCode()
		System.Boolean alwaysUnlocked = this.AlwaysUnlocked

		System.Int32 int32 = buffer.Add()
		ProjectM.RecipeDataAsset[] skins = this.Skins

		if (skins != 0)
		    System.Func`2<ProjectM.RecipeDataAsset,System.Boolean> <>9__22_0 = ProjectM.RecipeDataAsset/<>c.<>9__22_0

		    if (<>9__22_0 == 0)
		        ProjectM.RecipeDataAsset/<>c <>c = ProjectM.RecipeDataAsset/<>c.<>9
		        System.Func`2<ProjectM.RecipeDataAsset,System.Boolean> func = new System.Func`2<ProjectM.RecipeDataAsset,System.Boolean>()

		        func..ctor(<>c, {'<AddToRuntimeBuffer>b__22_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		         += 24
		        ProjectM.RecipeDataAsset/<>c.<>9 = func
		    endif
            

		    System.Collections.Generic.IEnumerable`1<ProjectM.RecipeDataAsset> iEnumerable = System.Linq.Enumerable.Where<ProjectM.RecipeDataAsset>(skins, <>9__22_0) //(IEnumerable`1 source, Func`2 predicate)

		    if (iEnumerable == 0)
                goto INSN_1849FCBB1
            endif

		    if (local3 < local15)
		        local3 += local3

		        if (local3 == local15)
                    goto INSN_1849FCB9A
                endif
		        local3 += 1
		    endif
            
		      = local3.
		      = local3.

		    [instruction error - managed method being called is null]
		    System.Boolean alwaysUnlocked2 = this.AlwaysUnlocked

		    System.Int32 int322 = buffer.Add()
		endwhile
        
		goto INSN_1849FCC00
        
		local17 += local17
		int322 += 312
		int322 += constant42

		INSN_1849FCBB1:

		if (iEnumerable == 0)
            goto INSN_1849FCBDE
        endif

		INSN_1849FCBDE:

		if (local20 != 0)
            goto INSN_1849FCC06
        endif
		endif
    
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1849FCC00:
		throw new System.NullReferenceException()

		INSN_1849FCC06:



	Generated Pseudocode:

	Declaring Type: ProjectM.RecipeDataAsset
	System.Void OnBeforeSerialize()



	Generated Pseudocode:

	Declaring Type: ProjectM.RecipeDataAsset
	System.Void OnAfterDeserialize()



	Generated Pseudocode:

	Declaring Type: ProjectM.RecipeDataAsset
	System.Void .ctor()
		this.CraftDuration = 1

		base..ctor()
		return


