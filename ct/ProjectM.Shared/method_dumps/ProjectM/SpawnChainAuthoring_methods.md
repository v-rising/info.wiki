Type: SpawnChainAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstEntityManager, GameObjectConversionSystem conversionSystem)
		ulong local5 = 0
		ulong local6 = 0
		ProjectM.SharedSpawnChainConfiguration chainConfiguration = this.ChainConfiguration
		ulong local9 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(chainConfiguration, local9) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.SpawnChainAsset spawnChainAsset = this.SpawnChainAsset
		    ulong local13 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(spawnChainAsset, local13) //(Object x, Object y)

		    if (boolean2 == False)

		        ProjectM.SpawnChainAssetElement mainElement = this.GetMainElement()
		        ProjectM.SharedSpawnChainConfiguration chainConfiguration2 = this.ChainConfiguration
		        ProjectM.SharedSpawnChainConfiguration/AutoChainTransitionArray autoTransitions = chainConfiguration2.AutoTransitions

		        System.Int32 count = autoTransitions.Count
		        System.Boolean local20 = count > 0
		        System.Collections.Generic.Dictionary`2<ProjectM.SpawnChainData/ElementName,System.Int32> dictionary = new System.Collections.Generic.Dictionary`2<ProjectM.SpawnChainData/ElementName,System.Int32>()

		        dictionary..ctor()
		        System.Collections.Generic.List`1<ProjectM.SpawnChainData/ElementName> list = new System.Collections.Generic.List`1<ProjectM.SpawnChainData/ElementName>()

		        list..ctor()
		        System.Collections.Generic.List`1<System.Collections.Generic.List`1<ProjectM.SpawnChainBlobAsset/ChainElementTransition>> list2 = new System.Collections.Generic.List`1<System.Collections.Generic.List`1<ProjectM.SpawnChainBlobAsset/ChainElementTransition>>()

		        list2..ctor()
		        System.Collections.Generic.List`1<ProjectM.SpawnChainAuthoring/ChildPrefabBinding> list3 = new System.Collections.Generic.List`1<ProjectM.SpawnChainAuthoring/ChildPrefabBinding>()

		        list3..ctor()
		        ProjectM.SpawnChainAuthoring/ChildPrefabArray childPrefabBindings = this.ChildPrefabBindings

		        System.Collections.Generic.IEnumerator`1<ProjectM.SpawnChainAuthoring/ChildPrefabBinding> enumerator = childPrefabBindings.GetEnumerator()

		        if (local6 < local27)
		            local6 += local6
		            local6 += 1
		        endif
                
		          = enumerator.

		        if (enumerator == 0)
                    goto INSN_1822B8E8A
                endif

		        if (local6 >= local29)
                    goto INSN_1822B8B0B
                endif
		        local6 += local6

		        if (local6 == local29)
                    goto INSN_1822B8C97
                endif
		        local6 += 1

		        INSN_1822B8B0B:
		          = local6.
		        System.Int64 local31 = 1

		        System.Boolean isValidChild = this.IsValidChild(local6, local31, local5) //(ChildPrefabBinding child, Boolean logErrors, ElementName& nativeElementName)

		        if (isValidChild != False)
		        endwhile
                
		        goto INSN_1822B997D
                

		        ProjectM.SpawnChainAssetElement configurationForChild = this.GetConfigurationForChild(local6) //(ChildPrefabBinding spawnChainChild)
		        ulong local36 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Equality(configurationForChild, local36) //(Object x, Object y)

		        if (boolean3 != False)
                    goto INSN_1822B8CB1
                endif
		        System.Int32 _size = list3._size

		        list3.Add(local6) //(T item)

		        list.Add(local5) //(T item)

		        dictionary.set_Item(local5, _size) //(TKey key, TValue value)
		        System.Collections.Generic.List`1<ProjectM.SpawnChainBlobAsset/ChainElementTransition> list4 = new System.Collections.Generic.List`1<ProjectM.SpawnChainBlobAsset/ChainElementTransition>()

		        list4..ctor()

		        list2.Add(list4) //(T item)
		        list4 += list4
		        list4 += constant85

		        INSN_1822B8C97:
		        list4 += list4
		        list4 += constant85

		        INSN_1822B8CB1:
		        System.Int64 local40 = 7
		        System.String[] local41 = new System.String[7]
		        local41[0] = "Spawn Chain '"

		        UnityEngine.GameObject gameObject = base.gameObject

		        System.String name = gameObject.name
		        local41[1] = name
		        local41[2] = "' has child mapping with ChainElementID '"
		        T[] _items = list2._items
		        System.Int32 length = _items.Length
		        local41[3] = length
		        local41[4] = "' that could not be found in configuration '"
		        ProjectM.SpawnChainAsset spawnChainAsset2 = this.SpawnChainAsset

		        System.String name2 = spawnChainAsset2.name
		        local41[5] = name2
		        local41[6] = "'."

		        System.String string = System.String.Concat(local41) //(String[] values)

		        UnityEngine.GameObject gameObject2 = base.gameObject

		        UnityEngine.Debug.LogError(string, gameObject2) //(Object message, Object context)

		        INSN_1822B8E8A:
		        local6 += 1
		        ulong local58 = 0

		        if (enumerator == 0)
                    goto INSN_1822B8F32
                endif

		        INSN_1822B8F32:

		        if (constant141 != 0)
                    goto INSN_1822B9983
                endif

		        if (local6 == 0)
                    goto INSN_1822B8F54
                endif
		        System.Int32 -1 = 4294967295

		        INSN_1822B8F54:

		        while (local58 < )

		            ProjectM.SpawnChainAssetElement configurationForChild2 = .GetConfigurationForChild(local58) //(ChildPrefabBinding spawnChainChild)

		            System.Boolean boolean4 = UnityEngine.Object.op_Equality(mainElement, configurationForChild2) //(Object x, Object y)
		            ProjectM.SpawnChainAssetElement/ElementTransition[] transitions = configurationForChild2.Transitions

		            if (local58 >= transitions.Length)
                        goto INSN_1822B92EE
                    endif
		            ProjectM.SpawnChainAssetElement/ElementTransition elementTransition = transitions[local58]
		            ProjectM.SpawnChainTransitionId transitionId = elementTransition.TransitionId

		            System.Boolean boolean5 = ProjectM.SpawnChainData/TransitionId.TryConvert(transitionId, local5) //(SpawnChainTransitionId transitionId, TransitionId& convertedId)

		            if (boolean5 != False)
		                ProjectM.SpawnChainAssetElement elementToSpawnOnTransition = elementTransition.ElementToSpawnOnTransition

		                [instruction error - managed method being called is null]

		                System.Boolean boolean6 = dictionary.TryGetValue(local5, local6) //(TKey key, TValue& value)

		                if (boolean6 == False)
                            goto INSN_1822B92E6
                        endif
		                System.Boolean endOfChainTransition = elementTransition.EndOfChainTransition
		                System.Int32 importance = elementTransition.Importance

		                boolean4.Add(local5) //(T item)
		                local58 += 1
		            endwhile
                    
		            goto INSN_1822B9A36
                    
		            System.Int64 local77 = 5
		            System.Object[] local78 = new System.Object[5]

		            UnityEngine.GameObject gameObject3 = .gameObject

		            System.String name3 = gameObject3.name
		            local78[0] = name3

		            System.String name4 = .name
		            local78[1] = name4
		            local78[2] = local85
		            local78[3] = local86
		            ulong local87 = 0

		            [instruction error - managed method being called is null]
		            local78[4] = configurationForChild2

		            System.String string2 = System.String.Format("Spawn Chain '{0}' uses configuration '{1}' that has element with ElementID '{2}' with a transition ID '{3}' that is invalid. Make sure transition ID is set and that it's shorter than {4} characters.", local78) //(String format, Object[] args)

		            UnityEngine.GameObject gameObject4 = .gameObject

		            UnityEngine.Debug.LogError(string2, gameObject4) //(Object message, Object context)

		            INSN_1822B92E6:
		            local58 += 1

		            INSN_1822B92EE:
		              = gameObject4.

		            System.Boolean boolean7 = UnityEngine.Object.op_Inequality()

		            if (boolean7 == False)
                        goto INSN_1822B94D8
                    endif

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            System.Boolean boolean8 = dictionary.TryGetValue(local5, local6) //(TKey key, TValue& value)

		            if (boolean8 == False)
                        goto INSN_1822B94D8
                    endif

		            boolean4.Add(local5) //(T item)

		            boolean4.Add(local5) //(T item)

		            INSN_1822B94D8:
		            local58 += 1
		            ulong local104 = 0
		        endwhile
                
		        System.Int32 3 = 3
		        System.Int64 local106 = 0x10000

		        ..ctor(3, local106) //(Allocator allocator, Int32 chunkSize)

		        ProjectM.SpawnChainBlobAsset spawnChainBlobAsset = .ConstructRoot<ProjectM.SpawnChainBlobAsset>()

		        Unity.Entities.BlobBuilderArray`1<ProjectM.SpawnChainBlobAsset/ChainElement> blobBuilderArray = .Allocate<ProjectM.SpawnChainBlobAsset/ChainElement>()

		        while (local104 < )

		            ProjectM.SpawnChainBlobAsset/ChainElement item = .Item

		            Unity.Entities.BlobBuilderArray`1<ProjectM.SpawnChainBlobAsset/ChainElementTransition> blobBuilderArray2 = .Allocate<ProjectM.SpawnChainBlobAsset/ChainElementTransition>()
		            ulong local117 = 0

		            while (local117 < )

		                ProjectM.SpawnChainBlobAsset/ChainElementTransition item2 = .Item
		                ulong local119 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                System.Int64 local120 = local117 * 44
		                T[] _items2 = list2._items
		                 local122 = _items2[local120]
		                 local123 = _items2[local120]
		                 local124 = _items2[local120]
		                item2.TransitionId = local122
		                item2. = local123
		                item2.EndOfChainTransition = local124
		                local117 += 1
		            endwhile
                    
		            ulong local125 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items3 = list._items
		            local104 += 1
		             local127 = _items3[local104]
		            item.Name = local127
		             local128 = _items3[local104]
		            item. = local128
		            item.ElementIndex = local104
		              = blobBuilderArray.
		            ulong local129 = 0

		            [instruction error - managed method being called is null]
		            item.PrefabType = local104
		              = blobBuilderArray.

		            System.Boolean boolean9 = .TryGetAutoChainConfig(local129, local6) //(SpawnChainAssetElement chainElement, AutoChainTransition& transitionData)

		            if (boolean9 == False)
                        goto INSN_1822B9766
                    endif

		            System.Boolean boolean10 = .TryConvertAutoChainData(local6, local5) //(AutoChainTransition transitionData, AutoChainTransitionConstants& result)

		            if (boolean10 == False)
                        goto INSN_1822B9766
                    endif
		            item.UseAutoTransition = True
		            item.AutoTransitionData = local5
		            item. = local5
		            item.AutoTransitionData.TransitionAfterDuration = local5
		            local104 += 1
		        endwhile
                
		        goto INSN_1822B9790
                
		        item.UseAutoTransition = False
		        ulong local134 = 0
		        item.AutoTransitionData = local134
		        item. = local134
		        item. = local134
		        item. = local134
		        item.AutoTransitionData.ChainElementTransitionIndex = local134
		        item.AutoTransitionData.TransitionAfterDuration = local134
		        local104 += 1

		        INSN_1822B9790:
		        spawnChainBlobAsset.MainElementIndex = local58

		        Unity.Entities.BlobAssetReference`1<ProjectM.SpawnChainBlobAsset> blobAssetReference = .CreateBlobAssetReference<ProjectM.SpawnChainBlobAsset>()

		        System.Boolean boolean11 = .AddComponentData<ProjectM.SpawnChainData/SpawnChainConstants>()
		          = boolean11.

		        System.Boolean boolean12 = .AddComponentData<ProjectM.SpawnChainData/SpawnChainInstance>()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainAuthoring
	System.Boolean TryGetAutoChainConfig(ProjectM.SpawnChainAssetElement chainElement, ProjectM.SharedSpawnChainConfiguration/AutoChainTransition& transitionData)
		ProjectM.SharedSpawnChainConfiguration chainConfiguration = this.ChainConfiguration
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(chainConfiguration, local5) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.SharedSpawnChainConfiguration chainConfiguration2 = this.ChainConfiguration

		    if (chainConfiguration2.AutoTransitions != 0)
		        ulong local8 = 0
		        ulong local9 = 0
		        ProjectM.SharedSpawnChainConfiguration/AutoChainTransitionArray autoTransitions = chainConfiguration2.AutoTransitions

		        System.Int32 count = autoTransitions.Count

		        if (local9 < count)
		            ProjectM.SharedSpawnChainConfiguration chainConfiguration3 = this.ChainConfiguration
		            ProjectM.SharedSpawnChainConfiguration/AutoChainTransitionArray autoTransitions2 = chainConfiguration3.AutoTransitions

		            ProjectM.SharedSpawnChainConfiguration/AutoChainTransition item = autoTransitions2.Item
		            ProjectM.SpawnChainAssetElement chainElement = item.ChainElement

		            System.Boolean boolean2 = UnityEngine.Object.op_Equality(chainElement, chainElement) //(Object x, Object y)
		            ProjectM.SharedSpawnChainConfiguration chainConfiguration4 = this.ChainConfiguration

		            if (boolean2 == False)
		                local8 += 1
		            endif
                    
		            ProjectM.SharedSpawnChainConfiguration/AutoChainTransitionArray autoTransitions3 = chainConfiguration4.AutoTransitions

		            ProjectM.SharedSpawnChainConfiguration/AutoChainTransition item2 = autoTransitions3.Item
		            transitionData. = item2
		        else
		            ulong local22 = 0
		        endif
                
		        return local22
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainAuthoring
	System.Boolean TryConvertAutoChainData(ProjectM.SharedSpawnChainConfiguration/AutoChainTransition transitionData, ProjectM.AutoChainTransitionConstants& result)
		ulong local3 = 0
		ProjectM.SpawnChainTransitionId transitionId = transitionData.TransitionId

		System.Boolean boolean = ProjectM.SpawnChainData/TransitionId.TryConvert(transitionId, local3) //(SpawnChainTransitionId transitionId, TransitionId& convertedId)

		if (boolean != False)
		    ulong local7 = 0
		    ProjectM.SpawnChainAssetElement chainElement = transitionData.ChainElement
		    ProjectM.SpawnChainAssetElement/ElementTransition[] transitions = chainElement.Transitions
		    System.Int32 length = transitions.Length

		    if (local7 < length)
		        ProjectM.SpawnChainAssetElement/ElementTransition elementTransition = transitions[local7]
		        ProjectM.SpawnChainTransitionId transitionId2 = elementTransition.TransitionId
		        ProjectM.SpawnChainTransitionId transitionId3 = transitionData.TransitionId

		        System.Boolean boolean2 = UnityEngine.Object.op_Equality(transitionId2, transitionId3) //(Object x, Object y)

		        if (boolean2 == False)
		            local7 += 1
		        endif
                

		        if (local7 == -1)
                    goto INSN_1822BA2A5
                endif
		        System.Single transitionAfterDuration = transitionData.TransitionAfterDuration
		        result.TransitionId = local3
		        result. = local3
		        result.TransitionAfterDuration = transitionAfterDuration
		        return True
		    endif
            

		    UnityEngine.GameObject gameObject = base.gameObject

		    System.String name = gameObject.name
		    ProjectM.SpawnChainTransitionId transitionId4 = transitionData.TransitionId

		    System.String string = System.String.Format("AutoTransition on '{0}' has an invalid transitionId '{1}'. Could not find transition with that ID inside target child element.", name, transitionId4) //(String format, Object arg0, Object arg1)

		    UnityEngine.GameObject gameObject2 = base.gameObject
		else

		    UnityEngine.GameObject gameObject3 = base.gameObject

		    System.String name2 = gameObject3.name
		    ProjectM.SpawnChainTransitionId transitionId5 = transitionData.TransitionId
		    ulong local31 = 0

		    [instruction error - managed method being called is null]
		    ulong local32 = 0

		    System.String string2 = System.String.Format("AutoTransition on '{0}' has an invalid transitionId '{1}'. Make sure it's set and that it's shorter than {2} characters.", name2, transitionId5, name2) //(String format, Object arg0, Object arg1, Object arg2)

		    UnityEngine.GameObject gameObject4 = base.gameObject
		endif
        

		UnityEngine.Debug.LogError(string2, gameObject4) //(Object message, Object context)
		ulong local37 = 0
		result.TransitionId = local37
		result. = local37
		result. = local37
		result. = local37
		result.ChainElementTransitionIndex = local37
		result.TransitionAfterDuration = local37
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainAuthoring
	System.Boolean IsValidChild(ProjectM.SpawnChainAuthoring/ChildPrefabBinding child, System.Boolean logErrors, ProjectM.SpawnChainData/ElementName& nativeElementName)
		ulong local4 = 0
		nativeElementName.ActualName = local4
		nativeElementName. = local4
		nativeElementName. = local4
		nativeElementName. = local4

		if (child != 0)
		    ProjectM.SpawnChainAssetElement chainElement = child.ChainElement

		    System.Boolean boolean = ProjectM.SpawnChainData/ElementName.TryConvert(chainElement, nativeElementName) //(SpawnChainAssetElement element, ElementName& convertedName)

		    if (boolean != False)
		        ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent> prefab = child.Prefab

		        System.Boolean isReferenceSet = prefab.IsReferenceSet

		        if (isReferenceSet == False)
                    goto INSN_1822BA073
                endif
		    else

		        if (logErrors != False)

		            UnityEngine.GameObject gameObject = base.gameObject

		            System.String name = gameObject.name
		            ulong local15 = 0

		            [instruction error - managed method being called is null]

		            System.String string = System.String.Format("Spawn Chain '{0}' has child mapping with invalid Child ID. Make sure it's set and that it's shorter than {1} characters.", name, name) //(String format, Object arg0, Object arg1)

		            UnityEngine.GameObject gameObject2 = base.gameObject

		            UnityEngine.Debug.LogError(string, gameObject2) //(Object message, Object context)
		        endif
                
		        ulong local21 = 0
		    endif
            
		    return local21
		endif
        

		if (logErrors != False)

		    UnityEngine.GameObject gameObject3 = base.gameObject

		    System.String name2 = gameObject3.name

		    System.String string2 = System.String.Concat("Spawn Chain '", name2, "' has child mapping with null Child target.") //(String str0, String str1, String str2)
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainAuthoring
	ProjectM.SpawnChainAssetElement GetConfigurationForChild(ProjectM.SpawnChainAuthoring/ChildPrefabBinding spawnChainChild)

		if (spawnChainChild != 0)
		    ProjectM.SpawnChainAsset spawnChainAsset = this.SpawnChainAsset
		    ulong local4 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(spawnChainAsset, local4) //(Object x, Object y)

		    if (boolean == False)
		        ProjectM.SpawnChainAsset spawnChainAsset2 = this.SpawnChainAsset
		        ulong local7 = 0
		        ProjectM.SpawnChainAssetElement[] chain = spawnChainAsset2.Chain
		        System.Int32 length = chain.Length

		        if (local7 < length)
		            ProjectM.SpawnChainAssetElement chainElement = spawnChainChild.ChainElement
		            ProjectM.SpawnChainAssetElement spawnChainAssetElement = chain[local7]

		            System.Boolean boolean2 = UnityEngine.Object.op_Equality(spawnChainAssetElement, chainElement) //(Object x, Object y)

		            if (boolean2 == False)
		                local7 += 1
		            endif
                    
		        endif
                
		        return local7
		    endif
            
		    ulong local14 = 0
		    return local14
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainAuthoring
	ProjectM.SpawnChainAssetElement GetMainElement()
		ProjectM.SharedSpawnChainConfiguration chainConfiguration = this.ChainConfiguration
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(chainConfiguration, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.SharedSpawnChainConfiguration chainConfiguration2 = this.ChainConfiguration
		    ProjectM.SpawnChainAssetElement mainElementOverride = chainConfiguration2.MainElementOverride
		    ulong local8 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(mainElementOverride, local8) //(Object x, Object y)

		    if (boolean2 != False)
		        ProjectM.SharedSpawnChainConfiguration chainConfiguration3 = this.ChainConfiguration
		        ProjectM.SpawnChainAssetElement mainElementOverride2 = chainConfiguration3.MainElementOverride
		        return mainElementOverride2
		    endif
            
		    ProjectM.SpawnChainAsset spawnChainAsset = this.SpawnChainAsset
		    ulong local14 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Equality(spawnChainAsset, local14) //(Object x, Object y)

		    if (boolean3 != False)
                goto INSN_1822B9D5F
            endif
		    ProjectM.SpawnChainAsset spawnChainAsset2 = this.SpawnChainAsset
		    ProjectM.SpawnChainAssetElement mainElement = spawnChainAsset2.MainElement
		    return mainElement

		    INSN_1822B9D5F:
		    ulong local18 = 0
		    return local18
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainAuthoring
	ProjectM.SpawnChainAssetElement GetVisualElement()
		ProjectM.SharedSpawnChainConfiguration chainConfiguration = this.ChainConfiguration
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(chainConfiguration, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.SharedSpawnChainConfiguration chainConfiguration2 = this.ChainConfiguration
		    ProjectM.SpawnChainAssetElement editorVisualsOverride = chainConfiguration2.EditorVisualsOverride
		    ulong local8 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(editorVisualsOverride, local8) //(Object x, Object y)

		    if (boolean2 != False)
		        ProjectM.SharedSpawnChainConfiguration chainConfiguration3 = this.ChainConfiguration
		        ProjectM.SpawnChainAssetElement editorVisualsOverride2 = chainConfiguration3.EditorVisualsOverride
		        return editorVisualsOverride2
		    endif
            

		    ProjectM.SpawnChainAssetElement mainElement = this.GetMainElement()
		    return mainElement
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainAuthoring
	ProjectM.SpawnChainAssetElement GetTileSettingsElement()
		ProjectM.SharedSpawnChainConfiguration chainConfiguration = this.ChainConfiguration
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(chainConfiguration, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.SharedSpawnChainConfiguration chainConfiguration2 = this.ChainConfiguration
		    ProjectM.SpawnChainAssetElement tileSettingsOverride = chainConfiguration2.TileSettingsOverride
		    ulong local8 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(tileSettingsOverride, local8) //(Object x, Object y)

		    if (boolean2 != False)
		        ProjectM.SharedSpawnChainConfiguration chainConfiguration3 = this.ChainConfiguration
		        ProjectM.SpawnChainAssetElement tileSettingsOverride2 = chainConfiguration3.TileSettingsOverride
		        return tileSettingsOverride2
		    endif
            

		    ProjectM.SpawnChainAssetElement mainElement = this.GetMainElement()
		    return mainElement
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainAuthoring
	System.Boolean TryGetTileSnappingSettings(ProjectM.TilePivotSettings& pivotSettings, ProjectM.TileSnapType& snapType, System.Nullable`1<ProjectM.HeightPlacementConfig>& heightPlacementConfig)
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor("TryGetTileSnappingSettings for SpawnChainAuthoring currently not available in builds.") //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainAuthoring
	System.Void ProjectM.Shared.IChunkSummaryDataSource.FillTree(ProjectM.Shared.ChunkSummaryBuilder summary)



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainAuthoring
	System.Void .ctor()

		base..ctor()
		return


