Type: RepairstationAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.RepairstationAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		ulong local5 = 0

		Unity.Entities.DynamicBuffer`1<ProjectM.RepairRequirementBuffer> dynamicBuffer = .AddBuffer<ProjectM.RepairRequirementBuffer>(entity) //(Entity entity)
		ProjectM.RepairDataComponent repairData = this.RepairData
		ulong local9 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(repairData, local9) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.RepairDataComponent repairData2 = this.RepairData
		    ProjectM.RepairDataComponent/RepairRequirement[] requirements = repairData2.Requirements
		    System.Int32 length = requirements.Length

		    if (local5 < length)
		        local5 += 1
		        local5 += 2
		        local5 += local5

		        System.Boolean boolean2 = UnityEngine.Object.op_Inequality()

		        if (boolean2 != False)

		            ProjectM.PrefabGuidComponent component = .GetComponent<ProjectM.PrefabGuidComponent>()
		            ulong local18 = 0

		            System.Int32 guidHash = component.GuidHash

		            System.Int32 int32 = component.Add(local18) //(T elem)
		        endif
                
		        local5 += 1
		    endif
            

		    Unity.Entities.DynamicBuffer`1<ProjectM.InventoryBuffer> dynamicBuffer2 = .AddBuffer<ProjectM.InventoryBuffer>(local9) //(Entity entity)

		    Unity.Entities.DynamicBuffer`1<ProjectM.Restricted_InventoryBuffer> dynamicBuffer3 = .AddBuffer<ProjectM.Restricted_InventoryBuffer>(local9) //(Entity entity)
		    ProjectM.RepairDataComponent repairData3 = this.RepairData
		    ulong local25 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Inequality(repairData3, local25) //(Object x, Object y)

		    if (boolean3 == False)
                goto INSN_1825C1C44
            endif
		    ProjectM.RepairDataComponent repairData4 = this.RepairData
		    ProjectM.RepairDataComponent/RepairRequirement[] requirements2 = repairData4.Requirements
		    System.Int32 length2 = requirements2.Length

		    if (local5 >= length2)
                goto INSN_1825C1C3C
            endif
		    local5 += 2
		    local5 += local5

		    System.Boolean boolean4 = UnityEngine.Object.op_Inequality()

		    if (boolean4 == False)
                goto INSN_1825C1C31
            endif

		    ProjectM.PrefabGuidComponent component2 = local30.GetComponent<ProjectM.PrefabGuidComponent>()

		    Unity.Entities.DynamicBuffer`1<ProjectM.InventoryBuffer> buffer = local30.GetBuffer<ProjectM.InventoryBuffer>()
		    ulong local36 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		    System.Int32 m_InternalCapacity = buffer.m_InternalCapacity
		    ulong local39 = 0

		    System.Int32 int322 = .Add(buffer) //(T elem)

		    Unity.Entities.DynamicBuffer`1<ProjectM.Restricted_InventoryBuffer> buffer2 = .GetBuffer<ProjectM.Restricted_InventoryBuffer>()
		    ulong local42 = 0

		    System.Int32 guidHash2 = component2.GuidHash

		    System.Int32 int323 = component2.Add()

		    INSN_1825C1C31:
		    local5 += 1

		    INSN_1825C1C3C:

		    INSN_1825C1C44:

		    System.Boolean boolean5 = local5.AddComponentData<ProjectM.InventoryOwner>()
		    ProjectM.PrefabGuidComponent spawnOnRepairPrefab = this.SpawnOnRepairPrefab
		    ulong local50 = 0

		    System.Boolean boolean6 = UnityEngine.Object.op_Inequality(spawnOnRepairPrefab, local50) //(Object x, Object y)

		    if (boolean6 == False)
                goto INSN_1825C1CC2
            endif
		    ProjectM.PrefabGuidComponent spawnOnRepairPrefab2 = this.SpawnOnRepairPrefab

		    System.Int32 guidHash3 = spawnOnRepairPrefab2.GuidHash

		    INSN_1825C1CC2:
		    System.Boolean transferTeamToRepairerTeam = this.TransferTeamToRepairerTeam
		    ProjectM.Sequencer.SequenceField repairSequence = this.RepairSequence
		    System.Boolean claimCastleAreaOnRepair = this.ClaimCastleAreaOnRepair

		    ProjectM.SequenceGUID sequenceGUID = repairSequence.Convert()

		    System.Boolean boolean7 = repairSequence.AddComponentData<ProjectM.Repairstation>()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RepairstationAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.InventoryBuffer>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RepairstationAuthoring
	System.Void .ctor()
		this.TransferTeamToRepairerTeam = True

		base..ctor()
		return


