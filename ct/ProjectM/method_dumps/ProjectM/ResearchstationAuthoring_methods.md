Type: ResearchstationAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.ResearchstationAuthoring
	System.Collections.Generic.List`1<ProjectM.TechDataAsset> get_UsedTechs()

		if (this.Techs != 0)
		    System.Collections.Generic.List`1<ProjectM.TechDataAsset> list = new System.Collections.Generic.List`1<ProjectM.TechDataAsset>()

		    list..ctor()
		    ProjectM.ResearchstationAuthoring/TechArray techs = this.Techs

		    ProjectM.TechDataAsset[] techDataAssetArray = techs.ToArray()

		    list.AddRange(techDataAssetArray) //(IEnumerable`1 collection)
		    return list
		endif
        
		ulong local4 = 0
		return local4
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ResearchstationAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField activeSequence = this.ActiveSequence
		ulong local6 = 0

		ProjectM.SequenceGUID sequenceGUID = activeSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField inactiveSequence = this.InactiveSequence

		ProjectM.SequenceGUID sequenceGUID2 = inactiveSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField researchCompletedGuid = this.ResearchCompletedGuid

		ProjectM.SequenceGUID sequenceGUID3 = researchCompletedGuid.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = researchCompletedGuid.AddComponentData<ProjectM.ResearchStation>()

		Unity.Entities.DynamicBuffer`1<ProjectM.ResearchBuffer> dynamicBuffer = researchCompletedGuid.AddBuffer<ProjectM.ResearchBuffer>(entity) //(Entity entity)
		ProjectM.ResearchstationAuthoring/TechArray techs = this.Techs

		System.Int32 length = techs.Length

		if (local6 < length)
		    ProjectM.ResearchstationAuthoring/TechArray techs2 = this.Techs

		    ProjectM.TechDataAsset item = techs2.Item
		    ulong local24 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(item, local24) //(Object x, Object y)

		    if (boolean2 == False)
		        ulong local26 = 0

		        System.Int32 guidHash = item.GuidHash

		        System.Int32 int32 = item.Add(local26) //(T elem)
		    endif
            
		    ProjectM.ResearchstationAuthoring/TechArray techs3 = this.Techs
		    local6 += 1
		endif
        

		Unity.Entities.DynamicBuffer`1<ProjectM.DiscoverCostBuffer> dynamicBuffer2 = techs.AddBuffer<ProjectM.DiscoverCostBuffer>()
		ProjectM.ResearchstationAuthoring/DiscoverRequirement[] discoverCosts = this.DiscoverCosts

		if (local6 < discoverCosts.Length)
		    System.Int32 2 = 2
		     += 2

		    System.Boolean boolean3 = UnityEngine.Object.op_Inequality()

		    if (boolean3 != False)
		        ProjectM.ResearchstationAuthoring/DiscoverRequirement[] discoverCosts2 = this.DiscoverCosts

		        ProjectM.PrefabGuidComponent component = .GetComponent<ProjectM.PrefabGuidComponent>()
		        ProjectM.ResearchstationAuthoring/DiscoverRequirement[] discoverCosts3 = this.DiscoverCosts
		        local6 += local6
		        ulong local38 = 0

		        System.Int32 guidHash2 = component.GuidHash

		        System.Int32 int322 = component.Add(local38) //(T elem)
		    endif
            
		    ProjectM.ResearchstationAuthoring/DiscoverRequirement[] discoverCosts4 = this.DiscoverCosts
		    local6 += 1

		    if (discoverCosts4 == 0)
		    endwhile
            
		    goto INSN_1825C45DB
            
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.StationBonusBuffer> dynamicBuffer3 = discoverCosts.AddBuffer<ProjectM.StationBonusBuffer>(local6) //(Entity entity)
		    ProjectM.ResearchstationAuthoring/StationBonusArray bonuses = this.Bonuses

		    System.Int32 length2 = bonuses.Length

		    if (local6 < length2)
		        ProjectM.ResearchstationAuthoring/StationBonusArray bonuses2 = this.Bonuses

		        ProjectM.StationBonusDataComponent item2 = bonuses2.Item
		        ulong local48 = 0

		        System.Boolean boolean4 = UnityEngine.Object.op_Equality(item2, local48) //(Object x, Object y)

		        if (boolean4 == False)

		            ProjectM.PrefabGuidComponent component2 = item2.GetComponent<ProjectM.PrefabGuidComponent>()

		            System.Int32 guidHash3 = component2.GuidHash

		            System.Int32 int323 = component2.Add(guidHash3) //(T elem)
		        endif
                
		        ProjectM.ResearchstationAuthoring/StationBonusArray bonuses3 = this.Bonuses
		        local6 += 1

		        if (bonuses3 == 0)
		        else

		            System.Boolean boolean5 = bonuses.AddComponent<ProjectM.HaveUnlocksInStation>(entity) //(Entity entity)
		            return
		        endif
                
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ResearchstationAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.ResearchBuffer>(this) //(StunlockBehaviour componentSource)

		ProjectM.InventoryComponent component = base.GetComponent<ProjectM.InventoryComponent>()
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(component, local4) //(Object x, Object y)

		if (boolean != False)

		    syncedCollection.Include<ProjectM.InventoryBuffer>(this) //(StunlockBehaviour componentSource)
		endif
        

		ProjectM.TeamComponent component2 = base.GetComponent<ProjectM.TeamComponent>()
		ulong local8 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(component2, local8) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_1825C4863
        endif

		syncedCollection.Include<ProjectM.Team>(this) //(StunlockBehaviour componentSource)

		INSN_1825C4863:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ResearchstationAuthoring
	System.Void .ctor()

		base..ctor()
		return


