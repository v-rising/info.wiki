Type: NetworkedComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkedComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		if (this.DisableWhenNoPlayersInRange != False)

		    if (this.AlwaysNetworked == False)

		        System.Boolean boolean = ProjectM.ConversionUtilities.HasTransform(this) //(Component component)

		        if (boolean != False)

		            System.Boolean boolean2 = this.AddComponent<ProjectM.DisableWhenNoPlayersInRange>(entity) //(Entity entity)
		        endif
                

		        System.Boolean boolean3 = this.DisableIgnoreListServer()

		        if (boolean3 == False)
                    goto INSN_18386EDB1
                endif
		        ProjectM.WorldType[] local10 = new ProjectM.WorldType[1]
		        local10[0] = 4

		        ProjectM.ConversionUtilities.StripComponentFromWorldsExcept<ProjectM.DisableWhenNoPlayersInRange>()

		        INSN_18386EDB1:

		        if (local10.Length != 0)
                    goto INSN_18386EF1D
                endif

		        ProjectM.AbilityComponent component = base.GetComponent<ProjectM.AbilityComponent>()
		        ulong local14 = 0

		        System.Boolean boolean4 = UnityEngine.Object.op_Inequality(component, local14) //(Object x, Object y)

		        if (boolean4 != False)
                    goto INSN_18386EF1D
                endif

		        ProjectM.AbilityGroupComponent component2 = base.GetComponent<ProjectM.AbilityGroupComponent>()
		        ulong local18 = 0

		        System.Boolean boolean5 = UnityEngine.Object.op_Inequality(component2, local18) //(Object x, Object y)

		        if (boolean5 != False)
                    goto INSN_18386EF1D
                endif

		        ProjectM.AbilityGroupSlotComponent component3 = base.GetComponent<ProjectM.AbilityGroupSlotComponent>()
		        ulong local22 = 0

		        System.Boolean boolean6 = UnityEngine.Object.op_Inequality(component3, local22) //(Object x, Object y)

		        if (boolean6 != False)
                    goto INSN_18386EF1D
                endif

		        ProjectM.BuffComponent component4 = base.GetComponent<ProjectM.BuffComponent>()
		        ulong local26 = 0

		        System.Boolean boolean7 = UnityEngine.Object.op_Inequality(component4, local26) //(Object x, Object y)

		        if (boolean7 == False)
                    goto INSN_18386EF61
                endif

		        INSN_18386EF1D:
		        ProjectM.WorldType[] local28 = new ProjectM.WorldType[1]
		        local28[0] = 2

		        ProjectM.ConversionUtilities.StripComponentFromWorldsExcept<ProjectM.DisableWhenNoPlayersInRange>()
		    endif
            
		    ProjectM.Network.NetworkedTypeEnum type = this.Type

		    if (type <= 1)
                goto INSN_18386F144
            endif

		    System.Boolean boolean8 = .AddComponent<ProjectM.Network.Networked>(entity) //(Entity entity)

		    System.Boolean boolean9 = .AddComponent<ProjectM.Network.NetworkId>(entity) //(Entity entity)

		    if (type != 1)
                goto INSN_18386EFCD
            endif

		    System.Boolean boolean10 = .AddComponentData<ProjectM.Network.UpToDateUserBitMask>()

		    INSN_18386EFCD:

		    System.Boolean boolean11 = .AddComponentData<ProjectM.Network.NetworkedTimeout>()

		    if (this.AlwaysNetworked == False)
                goto INSN_18386F024
            endif

		    System.Boolean boolean12 = .AddComponent<ProjectM.Network.AlwaysNetworked>(entity) //(Entity entity)

		    INSN_18386F024:

		    if (this.AlwaysNetworked != False)
                goto INSN_18386F040
            endif

		    INSN_18386F040:

		    if (this.AlwaysNetworked == False)
                goto INSN_18386F04F
            endif

		    INSN_18386F04F:

		    System.Boolean boolean13 = .AddComponentData<ProjectM.Network.NetworkedSettings>()

		    if (this.SyncTo != 1)
                goto INSN_18386F087
            endif

		    Unity.Entities.DynamicBuffer`1<ProjectM.Network.OnlySyncToUserBuffer> dynamicBuffer = .AddBuffer<ProjectM.Network.OnlySyncToUserBuffer>(entity) //(Entity entity)

		    INSN_18386F087:

		    ProjectM.SyncedCollection synced = ProjectM.ConversionUtilities.GetSynced(this) //(Component component)

		    ProjectM.NetworkSnapshotIdentifier snapshotIdentifier = synced.GetSnapshotIdentifier()

		    Unity.Entities.EntityManagerManagedComponentExtensions.AddComponentData<ProjectM.NetworkSnapshotIdentifier>()

		    Unity.Entities.DynamicBuffer`1<ProjectM.Network.NetSnapshot> dynamicBuffer2 = synced.AddBuffer<ProjectM.Network.NetSnapshot>(entity) //(Entity entity)
		    ulong local47 = 0

		    System.Boolean boolean14 = synced.AddSharedComponentData<ProjectM.Network.NetworkSnapshotType>(entity, local47) //(Entity entity, T componentData)

		    System.Boolean boolean15 = synced.AddComponentData<ProjectM.Network.NetworkSnapshot>(entity, local47) //(Entity entity, T componentData)

		    System.Boolean boolean16 = synced.AddComponent<ProjectM.Network.ClientNetworkSnapshotState>(entity) //(Entity entity)

		    System.Boolean boolean17 = synced.AddComponentData<ProjectM.Network.FrameChanged>()

		    Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer> dynamicBuffer3 = synced.AddBuffer<ProjectM.Network.SnapshotFrameChangedBuffer>(entity) //(Entity entity)

		    INSN_18386F144:
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkedComponent
	System.Boolean DisableIgnoreListServer()

		ProjectM.AbilityComponent component = base.GetComponent<ProjectM.AbilityComponent>()
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(component, local3) //(Object x, Object y)

		if (boolean == False)

		    ProjectM.AbilityGroupComponent component2 = base.GetComponent<ProjectM.AbilityGroupComponent>()
		    ulong local7 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(component2, local7) //(Object x, Object y)

		    if (boolean2 == False)

		        ProjectM.AbilityGroupSlotComponent component3 = base.GetComponent<ProjectM.AbilityGroupSlotComponent>()
		        ulong local11 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Inequality(component3, local11) //(Object x, Object y)

		        if (boolean3 == False)

		            ProjectM.BuffComponent component4 = base.GetComponent<ProjectM.BuffComponent>()
		            ulong local15 = 0

		            System.Boolean boolean4 = UnityEngine.Object.op_Inequality(component4, local15) //(Object x, Object y)

		            if (boolean4 == False)

		                ProjectM.CastleBuilding.CastleWorkstationComponent component5 = base.GetComponent<ProjectM.CastleBuilding.CastleWorkstationComponent>()
		                ulong local19 = 0

		                System.Boolean boolean5 = UnityEngine.Object.op_Inequality(component5, local19) //(Object x, Object y)
		                return boolean5
		            endif
                    
		            return True



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkedComponent
	System.Boolean DisableIgnoreListClient()

		ProjectM.AbilityComponent component = base.GetComponent<ProjectM.AbilityComponent>()
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(component, local3) //(Object x, Object y)

		if (boolean == False)

		    ProjectM.AbilityGroupComponent component2 = base.GetComponent<ProjectM.AbilityGroupComponent>()
		    ulong local7 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(component2, local7) //(Object x, Object y)

		    if (boolean2 == False)

		        ProjectM.AbilityGroupSlotComponent component3 = base.GetComponent<ProjectM.AbilityGroupSlotComponent>()
		        ulong local11 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Inequality(component3, local11) //(Object x, Object y)

		        if (boolean3 == False)

		            ProjectM.BuffComponent component4 = base.GetComponent<ProjectM.BuffComponent>()
		            ulong local15 = 0

		            System.Boolean boolean4 = UnityEngine.Object.op_Inequality(component4, local15) //(Object x, Object y)
		            return boolean4
		        endif
                
		        return True



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkedComponent
	ProjectM.SyncedCollection GetSynced()

		ProjectM.SyncedCollection synced = ProjectM.ConversionUtilities.GetSynced(this) //(Component component)
		return synced



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkedComponent
	ProjectM.ContentTesting.TestGroupFlags get_TestGroups()
		return 256



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkedComponent
	System.Void Test(ProjectM.ContentTesting.TestContext`1<UnityEngine.GameObject> context, System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue> outIssues)
		. = 18446744073709551614
		ulong local3 = 0

		System.Boolean boolean = ProjectM.ConversionUtilities.HasTransform(this) //(Component component)

		if (boolean == False)

		    ProjectM.SyncedCollection synced = ProjectM.ConversionUtilities.GetSynced(this) //(Component component)
		    System.Collections.Generic.List`1<ProjectM.SyncedComponent> _included = synced._included

		    if (synced == 0)
                goto INSN_18386F80C
            endif

		    if (local3 < local11)
		        local3 += local3

		        if (local3 == local11)
                    goto INSN_18386F7AD
                endif
		        local3 += 1
		    endif
            
		      = synced.

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Translation' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    [instruction error - managed method being called is null]

		    if (typeFromHandle != 0)
                goto INSN_18386F7C7
            endif

		    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Rotation' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    [instruction error - managed method being called is null]

		    if (typeFromHandle2 != 0)
                goto INSN_18386F7CC
            endif

		    System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'Scale' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    [instruction error - managed method being called is null]

		    if (typeFromHandle3 != 0)
                goto INSN_18386F7CC
            endif

		    System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'NonUniformScale' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    [instruction error - managed method being called is null]

		    if (typeFromHandle4 != 0)
		    endwhile
            
		    goto INSN_18386F85F
            

		    INSN_18386F7AD:
		    typeFromHandle4 += typeFromHandle4
		    typeFromHandle4 += constant22

		    INSN_18386F7C7:

		    INSN_18386F7CC:

		    System.String string = System.String.Format()
		    System.Int32 16 = 16

		    ProjectM.ContentTesting.ContentIssue contentIssue = ProjectM.ContentTesting.ContentIssue.CreateError(16, string, this) //(IssueCategory category, String title, Object asset)

		    outIssues.Add(contentIssue) //(T item)

		    INSN_18386F80C:

		    if (synced == 0)
                goto INSN_18386F839
            endif

		    INSN_18386F839:

		    if (local31 != 0)
                goto INSN_18386F865
            endif
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_18386F85F:
		throw new System.NullReferenceException()

		INSN_18386F865:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkedComponent
	System.Void .ctor()
		this.DisableWhenNoPlayersInRange = True
		this.BasePriority = -1
		this.SyncRate = -1

		base..ctor()
		return


