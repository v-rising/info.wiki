Type: Snapshot_fhcdfebdc


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_fhcdfebdc
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 11 = 11
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local7 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local9 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local9, 5) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item != 0)

		        ProjectM.Network.NetworkSync.WriteNetworkId()

		        .set_Item()
		    endif
            

		    if (item == 0)
                goto INSN_184DBD401
            endif
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_184DBD401
            endif
		    System.Single lifeTime_Duration = this.LifeTime_Duration
		    ulong local22 = 0

		    if (local22 > lifeTime_Duration)
                goto INSN_184DBD1F2
            endif

		    if (lifeTime_Duration <= 10000)
                goto INSN_184DBD394
            endif

		    INSN_184DBD1F2:
		    System.Object[] local23 = new System.Object[4]

		    if (local23 == 0)
                goto INSN_184DBD246
            endif

		    if (local23 == 0)
                goto INSN_184DBD577
            endif

		    INSN_184DBD246:
		    local23[0] = local23

		    if (local23 == 0)
                goto INSN_184DBD299
            endif

		    if (local23 == 0)
                goto INSN_184DBD597
            endif

		    INSN_184DBD299:
		    local23[1] = local23

		    if (local23 == 0)
                goto INSN_184DBD2E9
            endif

		    if (local23 == 0)
                goto INSN_184DBD5B7
            endif

		    INSN_184DBD2E9:
		    local23[2] = local23

		    if (local23 == 0)
                goto INSN_184DBD339
            endif

		    if (local23 == 0)
                goto INSN_184DBD5D7
            endif

		    INSN_184DBD339:
		    local23[3] = local23

		    System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local23) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single lifeTime_Duration2 = this.LifeTime_Duration

		    INSN_184DBD394:
		    local25 = lifeTime_Duration2

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_184DBD3A7
            endif

		    if (lifeTime_Duration2 <= 10000)
                goto INSN_184DBD3AA
            endif

		    INSN_184DBD3A7:

		    INSN_184DBD3AA:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_184DBD3BE
            endif

		    if (local22 <= 10000)
                goto INSN_184DBD3C1
            endif

		    INSN_184DBD3BE:
		    ulong local32 = 0

		    INSN_184DBD3C1:
		    ulong local34 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local32, local34, 10000, local35) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184DBD401:

		    if (item == 0)
                goto INSN_184DBD415
            endif
		    System.Boolean projectileDestroyData_HasHitTarget = this.ProjectileDestroyData_HasHitTarget

		    netBuffer.Write(projectileDestroyData_HasHitTarget) //(Boolean value)

		    INSN_184DBD415:

		    if (item == 0)
                goto INSN_184DBD4CB
            endif
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    if (string == 0)
                goto INSN_184DBD496
            endif

		    netBuffer.Write()
		    System.Single single = this.SpellMovement_StartPosition.y

		    netBuffer.Write(single) //(Single source)
		    System.Single single2 = this.SpellMovement_StartPosition.z

		    netBuffer.Write(single2) //(Single source)

		    INSN_184DBD496:

		    if (string == 0)
                goto INSN_184DBD4CB
            endif

		    netBuffer.Write()
		    System.Single single3 = this.SpellMovement_TargetPosition.y

		    netBuffer.Write(single3) //(Single source)
		    System.Single single4 = this.SpellMovement_TargetPosition.z

		    netBuffer.Write(single4) //(Single source)

		    INSN_184DBD4CB:
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (string == 0)
                goto INSN_184DBD53D
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_184DBD53D:
		    return
		    throw new System.NullReferenceException()

		    INSN_184DBD577:

		    INSN_184DBD597:

		    INSN_184DBD5B7:

		    INSN_184DBD5D7:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_fhcdfebdc
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 5 = 5
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 5) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

		[instruction error - managed method being called is null]

		if (local3 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    if (boolean != False)

		        ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		        this.EntityOwner_Owner = networkId
		    endif
            

		    if (local3 == 0)
                goto INSN_184DBCE4B
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_184DBCE4B
            endif
		    ulong local18 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local18, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.LifeTime_Duration = single

		    INSN_184DBCE4B:

		    if (local3 == 0)
                goto INSN_184DBCE5D
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()
		    this.ProjectileDestroyData_HasHitTarget = boolean3

		    INSN_184DBCE5D:

		    if (local3 == 0)
                goto INSN_184DBCEDF
            endif

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean4 == False)
                goto INSN_184DBCEAD
            endif

		    System.Single single2 = netBuffer.ReadFloat()
		    this.SpellMovement_StartPosition = single2

		    System.Single single3 = netBuffer.ReadFloat()
		    this.SpellMovement_StartPosition.y = single3

		    System.Single single4 = netBuffer.ReadFloat()
		    this.SpellMovement_StartPosition.z = single4

		    INSN_184DBCEAD:

		    if (boolean5 == False)
                goto INSN_184DBCEDF
            endif

		    System.Single single5 = netBuffer.ReadFloat()
		    this.SpellMovement_TargetPosition = single5

		    System.Single single6 = netBuffer.ReadFloat()
		    this.SpellMovement_TargetPosition.y = single6

		    System.Single single7 = netBuffer.ReadFloat()
		    this.SpellMovement_TargetPosition.z = single7

		    INSN_184DBCEDF:

		    if (local3 == 0)
                goto INSN_184DBCF4D
            endif

		    System.Boolean boolean6 = netBuffer.ReadBoolean()

		    if (boolean6 == False)
                goto INSN_184DBCF4D
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId2

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184DBCF4D:
		    return


