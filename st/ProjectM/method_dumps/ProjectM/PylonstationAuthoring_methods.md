Type: PylonstationAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationAuthoring
	System.Collections.Generic.List`1<ProjectM.RecipeDataAsset> get_UsedRecipes()

		if (this.Recipes != 0)
		    System.Collections.Generic.List`1<ProjectM.RecipeDataAsset> list = new System.Collections.Generic.List`1<ProjectM.RecipeDataAsset>()

		    list..ctor()
		    ProjectM.RecipeDataAsset[] recipes = this.Recipes

		    list.AddRange(recipes) //(IEnumerable`1 collection)
		    return list
		endif
        
		ulong local3 = 0
		return local3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationAuthoring
	System.Collections.Generic.List`1<ProjectM.UpgradeDataAsset> get_GetUpgrades()

		if (this.Upgrades != 0)
		    System.Collections.Generic.List`1<ProjectM.UpgradeDataAsset> list = new System.Collections.Generic.List`1<ProjectM.UpgradeDataAsset>()

		    list..ctor()
		    ProjectM.UpgradeDataAsset[] upgrades = this.Upgrades

		    list.AddRange(upgrades) //(IEnumerable`1 collection)
		    return list
		endif
        
		ulong local3 = 0
		return local3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationAuthoring
	System.Collections.Generic.List`1<ProjectM.CastleClaimDataAsset> get_GetCastleClaim()

		if (this.CastleClaimRequirements != 0)
		    System.Collections.Generic.List`1<ProjectM.CastleClaimDataAsset> list = new System.Collections.Generic.List`1<ProjectM.CastleClaimDataAsset>()

		    list..ctor()
		    ProjectM.CastleClaimDataAsset[] castleClaimRequirements = this.CastleClaimRequirements

		    list.AddRange(castleClaimRequirements) //(IEnumerable`1 collection)
		    return list
		endif
        
		ulong local3 = 0
		return local3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationAuthoring
	System.Collections.Generic.List`1<ProjectM.CastleDestroyDataAsset> get_GetCastleDestroy()

		if (this.CastleDestroyRequirements != 0)
		    System.Collections.Generic.List`1<ProjectM.CastleDestroyDataAsset> list = new System.Collections.Generic.List`1<ProjectM.CastleDestroyDataAsset>()

		    list..ctor()
		    ProjectM.CastleDestroyDataAsset[] castleDestroyRequirements = this.CastleDestroyRequirements

		    list.AddRange(castleDestroyRequirements) //(IEnumerable`1 collection)
		    return list
		endif
        
		ulong local3 = 0
		return local3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField claimGuid = this.ClaimGuid
		ulong local5 = 0
		ulong local6 = 0

		ProjectM.SequenceGUID sequenceGUID = claimGuid.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField levelUpGuid = this.LevelUpGuid

		ProjectM.SequenceGUID sequenceGUID2 = levelUpGuid.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField destroyGuid = this.DestroyGuid

		ProjectM.SequenceGUID sequenceGUID3 = destroyGuid.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField activeSequence = this.ActiveSequence

		ProjectM.SequenceGUID sequenceGUID4 = activeSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField inactiveSequence = this.InactiveSequence
		ulong local20 = 0

		ProjectM.SequenceGUID sequenceGUID5 = inactiveSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ulong local23 = 0
		System.Int32 slotsPerLevel = this.SlotsPerLevel

		System.Boolean boolean = inactiveSequence.AddComponentData<ProjectM.Pylonstation>()

		Unity.Entities.DynamicBuffer`1<ProjectM.RefinementstationRecipesBuffer> dynamicBuffer = inactiveSequence.AddBuffer<ProjectM.RefinementstationRecipesBuffer>(entity) //(Entity entity)
		ProjectM.RecipeDataAsset[] recipes = this.Recipes

		while (local6 < recipes.Length)
		    ProjectM.RecipeDataAsset recipeDataAsset = recipes[local6]
		    ulong local31 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(recipeDataAsset, local31) //(Object x, Object y)

		    if (boolean2 == False)
		        ulong local33 = 0

		        System.Int32 guidHash = recipeDataAsset.GuidHash

		        System.Int32 int32 = recipeDataAsset.Add(local33) //(T elem)
		    endif
            
		    ProjectM.RecipeDataAsset[] recipes2 = this.Recipes
		    local6 += 1
		endwhile
        

		Unity.Entities.DynamicBuffer`1<ProjectM.PylonstationUpgradesBuffer> dynamicBuffer2 = recipes2.AddBuffer<ProjectM.PylonstationUpgradesBuffer>(local6) //(Entity entity)
		ProjectM.UpgradeDataAsset[] upgrades = this.Upgrades

		if (local6 < upgrades.Length)
		    ProjectM.UpgradeDataAsset upgradeDataAsset = upgrades[local6]
		    ulong local41 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Equality(upgradeDataAsset, local41) //(Object x, Object y)

		    if (boolean3 == False)

		        System.Int32 guidHash2 = upgradeDataAsset.GuidHash

		        System.Int32 int322 = upgradeDataAsset.Add(guidHash2) //(T elem)
		    endif
            
		    ProjectM.UpgradeDataAsset[] upgrades2 = this.Upgrades
		    local6 += 1

		    if (upgrades2 == 0)
		    endwhile
            
		    goto INSN_184AED4B4
            
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.PylonstationCastleClaimBuffer> dynamicBuffer3 = upgrades.AddBuffer<ProjectM.PylonstationCastleClaimBuffer>(local6) //(Entity entity)
		    ProjectM.CastleClaimDataAsset[] castleClaimRequirements = this.CastleClaimRequirements

		    if (local6 < castleClaimRequirements.Length)
		        ProjectM.CastleClaimDataAsset castleClaimDataAsset = castleClaimRequirements[local6]
		        ulong local51 = 0

		        System.Boolean boolean4 = UnityEngine.Object.op_Equality(castleClaimDataAsset, local51) //(Object x, Object y)

		        if (boolean4 == False)

		            System.Int32 guidHash3 = castleClaimDataAsset.GuidHash

		            System.Int32 int323 = castleClaimDataAsset.Add(guidHash3) //(T elem)
		        endif
                
		        ProjectM.CastleClaimDataAsset[] castleClaimRequirements2 = this.CastleClaimRequirements
		        local6 += 1

		        if (castleClaimRequirements2 == 0)
		        endwhile
                
		        goto INSN_184AED579
                
		    else

		        Unity.Entities.DynamicBuffer`1<ProjectM.PylonstationCastleDestroyBuffer> dynamicBuffer4 = castleClaimRequirements.AddBuffer<ProjectM.PylonstationCastleDestroyBuffer>(local6) //(Entity entity)
		        ProjectM.CastleDestroyDataAsset[] castleDestroyRequirements = this.CastleDestroyRequirements

		        if (local6 < castleDestroyRequirements.Length)
		            ProjectM.CastleDestroyDataAsset castleDestroyDataAsset = castleDestroyRequirements[local6]
		            ulong local61 = 0

		            System.Boolean boolean5 = UnityEngine.Object.op_Equality(castleDestroyDataAsset, local61) //(Object x, Object y)

		            if (boolean5 == False)

		                System.Int32 guidHash4 = castleDestroyDataAsset.GuidHash

		                System.Int32 int324 = castleDestroyDataAsset.Add(guidHash4) //(T elem)
		            endif
                    
		            ProjectM.CastleDestroyDataAsset[] castleDestroyRequirements2 = this.CastleDestroyRequirements
		            local6 += 1

		            if (castleDestroyRequirements2 == 0)
		            endwhile
                    
		            goto INSN_184AED631
                    
		        else

		            Unity.Entities.DynamicBuffer`1<ProjectM.StationBonusBuffer> dynamicBuffer5 = castleDestroyRequirements.AddBuffer<ProjectM.StationBonusBuffer>(local6) //(Entity entity)
		            return
		        endif
                
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Pylonstation>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.UserOwner>(this) //(StunlockBehaviour componentSource)

		ProjectM.InventoryComponent component = base.GetComponent<ProjectM.InventoryComponent>()
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(component, local4) //(Object x, Object y)

		if (boolean != False)

		    syncedCollection.Include<ProjectM.InventoryBuffer>(this) //(StunlockBehaviour componentSource)

		    syncedCollection.Include<ProjectM.Restricted_InventoryBuffer>(this) //(StunlockBehaviour componentSource)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationAuthoring
	System.Void .ctor()
		this.SlotsPerLevel = 2

		base..ctor()
		return


