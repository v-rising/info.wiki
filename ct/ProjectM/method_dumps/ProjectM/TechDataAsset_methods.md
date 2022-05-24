Type: TechDataAsset


	Generated Pseudocode:

	Declaring Type: ProjectM.TechDataAsset
	System.Int32 get_GuidHash()
		System.String _Guid = this._Guid

		System.Object object = _Guid.Clone()
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TechDataAsset
	ProjectM.PrefabGUID GetPrefabGUID()
		System.String _Guid = this._Guid

		System.Object object = _Guid.Clone()
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TechDataAsset
	System.Void Convert(Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		Unity.Entities.Entity entity = conversionSystem.CreateAdditionalEntity(this) //(Object uobject)

		System.Boolean boolean = conversionSystem.AddComponent<Unity.Entities.Prefab>(entity) //(Entity entity)
		System.String _Guid = this._Guid

		System.Int32 hashCode = _Guid.GetHashCode()
		ProjectM.BasicTimerSettings craftDurationTimer = this.CraftDurationTimer
		ProjectM.TechCateogry techCateogry = this.TechCateogry

		System.Boolean boolean2 = _Guid.AddComponentData<ProjectM.TechData>()

		Unity.Entities.DynamicBuffer`1<ProjectM.TechUnlockRecipeBuffer> dynamicBuffer = .AddBuffer<ProjectM.TechUnlockRecipeBuffer>(entity) //(Entity entity)
		System.Collections.Generic.List`1<ProjectM.RecipeDataAsset> unlocksRecipes = this.UnlocksRecipes
		System.Int32 32 = 32

		while (local4 < )
		    ulong local18 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = unlocksRecipes._items
		     local20 = _items[]
		    ulong local22 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Inequality()

		    if (boolean3 != False)
		        System.Collections.Generic.List`1<ProjectM.RecipeDataAsset> unlocksRecipes2 = this.UnlocksRecipes

		        [instruction error - managed method being called is null]

		        System.Int32 int32 = boolean3.Add(boolean3) //(T elem)
		    endif
            
		    System.Collections.Generic.List`1<ProjectM.RecipeDataAsset> unlocksRecipes3 = this.UnlocksRecipes
		    local4 += 1
		     += 8
		endwhile
        

		Unity.Entities.DynamicBuffer`1<ProjectM.TechUnlockBlueprintBuffer> dynamicBuffer2 = .AddBuffer<ProjectM.TechUnlockBlueprintBuffer>(local22) //(Entity entity)
		System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.BlueprintDataComponent>> unlockBlueprints = this.UnlockBlueprints
		System.Int64 local30 = 32

		if (local4 < )
		    ulong local31 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items2 = unlockBlueprints._items

		    if (constant72 != local4)
		        System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.BlueprintDataComponent>> unlockBlueprints2 = this.UnlockBlueprints

		        [instruction error - managed method being called is null]

		        System.Int32 int322 = _items2.Add()
		    endif
            
		    System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.BlueprintDataComponent>> unlockBlueprints3 = this.UnlockBlueprints
		    local4 += 1
		    local30 += 8

		    if (unlockBlueprints3 == 0)
		    endwhile
            
		    goto INSN_182C29A1F
            
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.TechUnlockAbilityBuffer> dynamicBuffer3 = .AddBuffer<ProjectM.TechUnlockAbilityBuffer>(local22) //(Entity entity)
		    System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.VBloodAbilityDataAuthoring>> unlockAbilities = this.UnlockAbilities
		    System.Int64 local39 = 32

		    if (local4 < )
		        ulong local40 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items3 = unlockAbilities._items

		        if (constant83 != local4)
		            System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.VBloodAbilityDataAuthoring>> unlockAbilities2 = this.UnlockAbilities

		            [instruction error - managed method being called is null]

		            System.Int32 int323 = _items3.Add()
		        endif
                
		        System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.VBloodAbilityDataAuthoring>> unlockAbilities3 = this.UnlockAbilities
		        local4 += 1
		        local39 += 8

		        if (unlockAbilities3 == 0)
		        endwhile
                
		        goto INSN_182C29ADE
                
		    else

		        Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionBookShapeshiftElement> dynamicBuffer4 = .AddBuffer<ProjectM.ProgressionBookShapeshiftElement>(local22) //(Entity entity)
		        System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.VBloodShapeshiftDataAuthoring>> unlockShapeshift = this.UnlockShapeshift
		        System.Int64 local48 = 32

		        if (local4 < )
		            ulong local49 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items4 = unlockShapeshift._items

		            if (constant94 != local4)
		                System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.VBloodShapeshiftDataAuthoring>> unlockShapeshift2 = this.UnlockShapeshift

		                [instruction error - managed method being called is null]

		                System.Int32 int324 = _items4.Add()
		            endif
                    
		            System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.VBloodShapeshiftDataAuthoring>> unlockShapeshift3 = this.UnlockShapeshift
		            local4 += 1
		            local48 += 8

		            if (unlockShapeshift3 == 0)
		            endwhile
                    
		            goto INSN_182C29B9E
                    
		        else

		            Unity.Entities.DynamicBuffer`1<ProjectM.TechRequirementBuffer> dynamicBuffer5 = .AddBuffer<ProjectM.TechRequirementBuffer>(local22) //(Entity entity)
		            System.Collections.Generic.List`1<ProjectM.TechDataAsset> techRequirements = this.TechRequirements
		            System.Int64 local57 = 32

		            if (local4 < )
		                ulong local58 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                T[] _items5 = techRequirements._items
		                 local60 = _items5[local57]
		                  = .

		                System.Int32 hashCode2 = local60.GetHashCode()

		                System.Int32 int325 = local60.Add(hashCode2) //(T elem)
		                System.Collections.Generic.List`1<ProjectM.TechDataAsset> techRequirements2 = this.TechRequirements
		                local4 += 1
		                local57 += 8

		                if (techRequirements2 == 0)
		                endwhile
                        
		                goto INSN_182C29C5C
                        
		            else

		                Unity.Entities.DynamicBuffer`1<ProjectM.TechItemRequirementBuffer> dynamicBuffer6 = .AddBuffer<ProjectM.TechItemRequirementBuffer>(local22) //(Entity entity)
		                System.Collections.Generic.List`1<ProjectM.ItemCost> cost = this.Cost
		                System.Int64 local66 = 32

		                if (local4 < )
		                    ulong local67 = 0

		                    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		                    System.Boolean isReferenceSet = local67.IsReferenceSet

		                    if (isReferenceSet != False)
		                        System.Collections.Generic.List`1<ProjectM.ItemCost> cost2 = this.Cost
		                        ulong local72 = 0

		                        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                        System.Collections.Generic.List`1<ProjectM.ItemCost> cost3 = this.Cost
		                        ulong local75 = 0

		                        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                        T[] _items6 = cost3._items

		                        [instruction error - managed method being called is null]

		                        System.Int32 int326 = local75.Add()
		                    endif
                            
		                    System.Collections.Generic.List`1<ProjectM.ItemCost> cost4 = this.Cost
		                    local4 += 1
		                    local66 += 16

		                    if (cost4 == 0)
		                    endwhile
                            
		                    goto INSN_182C29D74
                            
		                else
		                    System.Collections.Generic.List`1<ProjectM.SharedItemRequirementAsset> sharedCost = this.SharedCost

		                    if (sharedCost != 0)
		                        ulong local81 = 0
		                        System.Int64 local82 = 32
		                        ulong local83 = 0

		                        if (local83 < )
		                            ulong local84 = 0

		                            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                            T[] _items7 = sharedCost._items
		                             local86 = _items7[local82]

		                            System.Boolean boolean4 = UnityEngine.Object.op_Equality()

		                            if (boolean4 == False)
		                                System.Collections.Generic.List`1<ProjectM.SharedItemRequirementAsset> sharedCost2 = this.SharedCost
		                                ulong local91 = 0
		                                System.Int32 32 = 32
		                                  = boolean4.
		                                  = .

		                                if (local91 < sharedCost2)
		                                    ulong local92 = 0

		                                    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                                      = .

		                                    [instruction error - managed method being called is null]

		                                    System.Int32 int327 = local92.Add(boolean4) //(T elem)
		                                    local91 += 1
		                                     += 16
		                                endwhile
                                        
		                                goto INSN_182C2A253
                                        
		                            endif
                                    
		                            System.Collections.Generic.List`1<ProjectM.SharedItemRequirementAsset> sharedCost3 = this.SharedCost
		                            local81 += 1
		                            local82 += 8
		                            local83 = local81

		                            if (sharedCost3 == 0)
		                            endwhile
                                    
		                            goto INSN_182C29ECE
                                    
		                        else

		                            System.Int32 length = local4.Length

		                            ProjectM.TechItemRequirementBuffer item = local4.Item
		                            System.Int32 local98 = length - 1
		                            length = local98

		                            ProjectM.TechItemRequirementBuffer item2 = local4.Item
		                            ProjectM.PrefabGUID local101 = item2.Guid
		                            ProjectM.PrefabGUID local102 = item.Guid

		                            [instruction error - managed method being called is null]

		                            if (item2 == 0)
		                            else

		                                local102.set_Item(local98, item2) //(Int32 index, T value)
		                                local98 = length

		                                local102.RemoveAt(local98) //(Int32 index)
		                            endif
                                    
		                            length = local98
		                            ProjectM.ManagedTechData managedTechData = new ProjectM.ManagedTechData()

		                            managedTechData..ctor()
		                            System.Boolean overrideHUDData = this.OverrideHUDData
		                            managedTechData.OverrideHUDData = overrideHUDData
		                            ProjectM.AbilityGroupComponent overrideAbilitySource = this.OverrideAbilitySource
		                            ulong local108 = 0

		                            System.Boolean boolean5 = UnityEngine.Object.op_Inequality(overrideAbilitySource, local108) //(Object x, Object y)

		                            if (boolean5 == False)
                                        goto INSN_182C2A08D
                                    endif

		                            if (this.OverrideHUDData == False)
                                        goto INSN_182C2A08D
                                    endif
		                            ProjectM.AbilityGroupComponent overrideAbilitySource2 = this.OverrideAbilitySource
		                            UnityEngine.Sprite icon = overrideAbilitySource2.Icon
		                            managedTechData.Icon = icon
		                            ProjectM.AbilityGroupComponent overrideAbilitySource3 = this.OverrideAbilitySource
		                            StunLocalization.LocalizationKey name = overrideAbilitySource3.Name
		                            managedTechData.NameKey = name
		                            ProjectM.AbilityGroupComponent overrideAbilitySource4 = this.OverrideAbilitySource
		                            ProjectM.UI.LocalizedStringBuilder description = overrideAbilitySource4.Description

		                            UnityEngine.GameObject gameObject = overrideAbilitySource4.gameObject

		                            ProjectM.UI.LocalizedStringBuilderBase localizedStringBuilderBase = .Convert()
		                            managedTechData.Description = constant163

		                            INSN_182C2A08D:
		                            UnityEngine.Sprite icon2 = this.Icon
		                            managedTechData.Icon = icon2
		                            StunLocalization.LocalizationKey nameKey = this.NameKey
		                            managedTechData.NameKey = nameKey
		                            StunLocalization.LocalizationKey descriptionKey = this.DescriptionKey
		                            managedTechData.Description = descriptionKey
		                            System.String _Guid2 = this._Guid

		                            System.Int32 hashCode3 = _Guid2.GetHashCode()

		                            GameDataConversionUtilities.RegisterManagedPrefabData<ProjectM.ManagedTechData>()
		                            System.String _Guid3 = this._Guid

		                            [instruction error - managed method being called is null]

		                            if (hashCode3 == 0)
                                        goto INSN_182C2A121
                                    endif

		                            [instruction error - managed method being called is null]

		                            INSN_182C2A121:

		                            ProjectM.AssetGuid assetGuid = ProjectM.AssetGuid.FromString()
		                            System.String _Guid4 = this._Guid

		                            System.Int32 hashCode4 = _Guid4.GetHashCode()

		                            System.String name2 = base.name

		                            GameDataConversionUtilities.RegisterPrefab()
		                            System.String _Guid5 = this._Guid

		                            System.Int32 hashCode5 = _Guid5.GetHashCode()

		                            System.Boolean boolean6 = _Guid5.AddComponentData<ProjectM.PrefabGUID>()

		                            GameDataConversionUtilities.RegisterDataEvent<ProjectM.TechData>()
		                            return
		                        endif
                                
		                        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TechDataAsset
	System.Void .ctor()

		base..ctor()
		return


