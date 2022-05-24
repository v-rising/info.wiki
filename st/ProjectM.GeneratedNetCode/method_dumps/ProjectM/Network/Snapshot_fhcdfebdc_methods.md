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
                goto INSN_183638251
            endif
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_183638251
            endif
		    System.Single lifeTime_Duration = this.LifeTime_Duration
		    ulong local22 = 0

		    if (local22 > lifeTime_Duration)
                goto INSN_183638042
            endif

		    if (lifeTime_Duration <= 10000)
                goto INSN_1836381E4
            endif

		    INSN_183638042:
		    System.Object[] local23 = new System.Object[4]

		    if (local23 == 0)
                goto INSN_183638096
            endif

		    if (local23 == 0)
                goto INSN_1836383C7
            endif

		    INSN_183638096:
		    local23[0] = local23

		    if (local23 == 0)
                goto INSN_1836380E9
            endif

		    if (local23 == 0)
                goto INSN_1836383E7
            endif

		    INSN_1836380E9:
		    local23[1] = local23

		    if (local23 == 0)
                goto INSN_183638139
            endif

		    if (local23 == 0)
                goto INSN_183638407
            endif

		    INSN_183638139:
		    local23[2] = local23

		    if (local23 == 0)
                goto INSN_183638189
            endif

		    if (local23 == 0)
                goto INSN_183638427
            endif

		    INSN_183638189:
		    local23[3] = local23

		    System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local23) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single lifeTime_Duration2 = this.LifeTime_Duration

		    INSN_1836381E4:
		    local25 = lifeTime_Duration2

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_1836381F7
            endif

		    if (lifeTime_Duration2 <= 10000)
                goto INSN_1836381FA
            endif

		    INSN_1836381F7:

		    INSN_1836381FA:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_18363820E
            endif

		    if (local22 <= 10000)
                goto INSN_183638211
            endif

		    INSN_18363820E:
		    ulong local32 = 0

		    INSN_183638211:
		    ulong local34 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local32, local34, 10000, local35) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_183638251:

		    if (item == 0)
                goto INSN_183638265
            endif
		    System.Boolean projectileDestroyData_HasHitTarget = this.ProjectileDestroyData_HasHitTarget

		    netBuffer.Write(projectileDestroyData_HasHitTarget) //(Boolean value)

		    INSN_183638265:

		    if (item == 0)
                goto INSN_18363831B
            endif
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    if (string == 0)
                goto INSN_1836382E6
            endif

		    netBuffer.Write()
		    System.Single single = this.SpellMovement_StartPosition.y

		    netBuffer.Write(single) //(Single source)
		    System.Single single2 = this.SpellMovement_StartPosition.z

		    netBuffer.Write(single2) //(Single source)

		    INSN_1836382E6:

		    if (string == 0)
                goto INSN_18363831B
            endif

		    netBuffer.Write()
		    System.Single single3 = this.SpellMovement_TargetPosition.y

		    netBuffer.Write(single3) //(Single source)
		    System.Single single4 = this.SpellMovement_TargetPosition.z

		    netBuffer.Write(single4) //(Single source)

		    INSN_18363831B:
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (string == 0)
                goto INSN_18363838D
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_18363838D:
		    return
		    throw new System.NullReferenceException()

		    INSN_1836383C7:

		    INSN_1836383E7:

		    INSN_183638407:

		    INSN_183638427:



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
                goto INSN_183637C9B
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_183637C9B
            endif
		    ulong local18 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local18, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.LifeTime_Duration = single

		    INSN_183637C9B:

		    if (local3 == 0)
                goto INSN_183637CAD
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()
		    this.ProjectileDestroyData_HasHitTarget = boolean3

		    INSN_183637CAD:

		    if (local3 == 0)
                goto INSN_183637D2F
            endif

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean4 == False)
                goto INSN_183637CFD
            endif

		    System.Single single2 = netBuffer.ReadFloat()
		    this.SpellMovement_StartPosition = single2

		    System.Single single3 = netBuffer.ReadFloat()
		    this.SpellMovement_StartPosition.y = single3

		    System.Single single4 = netBuffer.ReadFloat()
		    this.SpellMovement_StartPosition.z = single4

		    INSN_183637CFD:

		    if (boolean5 == False)
                goto INSN_183637D2F
            endif

		    System.Single single5 = netBuffer.ReadFloat()
		    this.SpellMovement_TargetPosition = single5

		    System.Single single6 = netBuffer.ReadFloat()
		    this.SpellMovement_TargetPosition.y = single6

		    System.Single single7 = netBuffer.ReadFloat()
		    this.SpellMovement_TargetPosition.z = single7

		    INSN_183637D2F:

		    if (local3 == 0)
                goto INSN_183637D9D
            endif

		    System.Boolean boolean6 = netBuffer.ReadBoolean()

		    if (boolean6 == False)
                goto INSN_183637D9D
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId2

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_183637D9D:
		    return


