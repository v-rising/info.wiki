Type: RoofSetConversionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.RoofSetConversionSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		ProjectM.Roofs.RoofSetConversionSystem/<>c__DisplayClass0_0 enumeratorInstance = new ProjectM.Roofs.RoofSetConversionSystem/<>c__DisplayClass0_0()

		enumeratorInstance..ctor()
		System.Collections.Generic.Dictionary`2<ProjectM.Roofs.RoofCategoryType,ProjectM.Roofs.RoofCategoryAuthoring> dictionary = new System.Collections.Generic.Dictionary`2<ProjectM.Roofs.RoofCategoryType,ProjectM.Roofs.RoofCategoryAuthoring>()

		dictionary..ctor()
		enumeratorInstance.roofCategories = dictionary
		System.Collections.Generic.Dictionary`2<ProjectM.Roofs.RoofCategoryType,System.Collections.Generic.List`1<ProjectM.Roofs.RoofTileAuthoring>> dictionary2 = new System.Collections.Generic.Dictionary`2<ProjectM.Roofs.RoofCategoryType,System.Collections.Generic.List`1<ProjectM.Roofs.RoofTileAuthoring>>()

		dictionary2..ctor()
		enumeratorInstance.roofTiles = dictionary2

		Unity.Entities.EntityQueryBuilder entities = .Entities
		  = entities.
		  = entities.
		  = entities.
		  = entities.
		System.Int32 112 = 112

		..ctor(enumeratorInstance, {'<OnUpdate>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.Roofs.RoofCategoryAuthoring>()

		Unity.Entities.EntityQueryBuilder entities2 = .Entities
		  = entities2.
		  = entities2.
		  = entities2.
		  = entities2.
		System.Int32 112 = 112

		..ctor(enumeratorInstance, {'<OnUpdate>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.Roofs.RoofTileAuthoring>()
		System.Collections.Generic.Dictionary`2<ProjectM.Roofs.RoofCategoryType,ProjectM.Roofs.RoofCategoryAuthoring> roofCategories = enumeratorInstance.roofCategories

		System.Collections.Generic.Dictionary`2/ValueCollection<ProjectM.Roofs.RoofCategoryType,ProjectM.Roofs.RoofCategoryAuthoring> values = roofCategories.Values

		System.Collections.Generic.Dictionary`2/ValueCollection/Enumerator<TKey,TValue> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    System.Collections.Generic.Dictionary`2<ProjectM.Roofs.RoofCategoryType,System.Collections.Generic.List`1<ProjectM.Roofs.RoofTileAuthoring>> roofTiles = enumeratorInstance.roofTiles
		      = local3.

		    System.Collections.Generic.List`1<ProjectM.Roofs.RoofTileAuthoring> item = roofTiles.Item
		    System.Comparison`1<ProjectM.Roofs.RoofTileAuthoring> <>9__0_2 = ProjectM.Roofs.RoofSetConversionSystem/<>c.<>9__0_2

		    if (<>9__0_2 == 0)
		        ProjectM.Roofs.RoofSetConversionSystem/<>c <>c = ProjectM.Roofs.RoofSetConversionSystem/<>c.<>9
		        System.Comparison`1<ProjectM.Roofs.RoofTileAuthoring> comparison = new System.Comparison`1<ProjectM.Roofs.RoofTileAuthoring>()

		        comparison..ctor(<>c, {'<OnUpdate>b__0_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		         += 8
		        ProjectM.Roofs.RoofSetConversionSystem/<>c.<>9 = comparison
		    endif
            

		    item.Sort(<>9__0_2) //(Comparison`1 comparison)

		    Unity.Entities.Entity primaryEntity = base.GetPrimaryEntity(local3) //(Component component)

		    Unity.Entities.EntityManager dstEntityManager = base.DstEntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.Roofs.RoofTileVariations> dynamicBuffer = .AddBuffer<ProjectM.Roofs.RoofTileVariations>()

		    ..ctor()

		    while (local4 < )

		        ..ctor()

		        while (local4 < )

		            ProjectM.PrefabGuidComponent component = .GetComponent<ProjectM.PrefabGuidComponent>()

		            System.Int32 count = component.Count

		            .Add()
		            local4 += 1
		        endwhile
                

		        System.Int32 length = .Length

		        Unity.Collections.NativeArray`1<T> nativeArray = Unity.Collections.NativeList`1.op_Implicit()

		        .AddRange()

		        System.Int32 length2 = .Length
		        local3.m_value = length

		        .Dispose()
		    endwhile
            

		    Unity.Entities.EntityManager dstEntityManager2 = base.DstEntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.Roofs.RoofRootBlobElement> dynamicBuffer2 = .AddBuffer<ProjectM.Roofs.RoofRootBlobElement>()

		    .AddRange(local3) //(NativeArray`1 newElems)
		    throw new System.MissingMethodException()
		endif
        

		.Dispose()

		if (local64 != 0)
            goto INSN_184BE5711
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_184BE5711:



	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.RoofSetConversionSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.RoofSetConversionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


