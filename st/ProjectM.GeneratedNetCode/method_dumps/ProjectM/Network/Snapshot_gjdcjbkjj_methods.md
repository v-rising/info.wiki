Type: Snapshot_gjdcjbkjj


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_gjdcjbkjj
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 13 = 13
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local7 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local9 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local9, 6) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

		[instruction error - managed method being called is null]
		System.Int32 5 = 5

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item != 0)

		        ProjectM.Network.NetworkSync.WriteNetworkId()

		        .set_Item()
		    endif
            

		    if (item == 0)
                goto INSN_1836EB8D7
            endif
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_1836EB8D7
            endif
		    System.Single lifeTime_Duration = this.LifeTime_Duration
		    ulong local23 = 0

		    if (local23 > lifeTime_Duration)
                goto INSN_1836EB6C8
            endif

		    if (lifeTime_Duration <= 10000)
                goto INSN_1836EB86A
            endif

		    INSN_1836EB6C8:
		    System.Object[] local24 = new System.Object[4]

		    if (local24 == 0)
                goto INSN_1836EB71C
            endif

		    if (local24 == 0)
                goto INSN_1836EBAC2
            endif

		    INSN_1836EB71C:
		    local24[0] = local24

		    if (local24 == 0)
                goto INSN_1836EB76F
            endif

		    if (local24 == 0)
                goto INSN_1836EBAE2
            endif

		    INSN_1836EB76F:
		    local24[1] = local24

		    if (local24 == 0)
                goto INSN_1836EB7BF
            endif

		    if (local24 == 0)
                goto INSN_1836EBB02
            endif

		    INSN_1836EB7BF:
		    local24[2] = local24

		    if (local24 == 0)
                goto INSN_1836EB80F
            endif

		    if (local24 == 0)
                goto INSN_1836EBB22
            endif

		    INSN_1836EB80F:
		    local24[3] = local24

		    System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local24) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single lifeTime_Duration2 = this.LifeTime_Duration

		    INSN_1836EB86A:
		    local26 = lifeTime_Duration2

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_1836EB87D
            endif

		    if (lifeTime_Duration2 <= 10000)
                goto INSN_1836EB880
            endif

		    INSN_1836EB87D:

		    INSN_1836EB880:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_1836EB894
            endif

		    if (local23 <= 10000)
                goto INSN_1836EB897
            endif

		    INSN_1836EB894:
		    ulong local33 = 0

		    INSN_1836EB897:
		    ulong local35 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local33, local35, 10000, local36) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1836EB8D7:

		    if (item == 0)
                goto INSN_1836EB8EB
            endif
		    System.Boolean projectileDestroyData_HasHitTarget = this.ProjectileDestroyData_HasHitTarget

		    netBuffer.Write(projectileDestroyData_HasHitTarget) //(Boolean value)

		    INSN_1836EB8EB:

		    if (item == 0)
                goto INSN_1836EB9A1
            endif
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    if (string == 0)
                goto INSN_1836EB96C
            endif

		    netBuffer.Write()
		    System.Single single = this.SpellMovement_StartPosition.y

		    netBuffer.Write(single) //(Single source)
		    System.Single single2 = this.SpellMovement_StartPosition.z

		    netBuffer.Write(single2) //(Single source)

		    INSN_1836EB96C:

		    if (string == 0)
                goto INSN_1836EB9A1
            endif

		    netBuffer.Write()
		    System.Single single3 = this.SpellMovement_TargetPosition.y

		    netBuffer.Write(single3) //(Single source)
		    System.Single single4 = this.SpellMovement_TargetPosition.z

		    netBuffer.Write(single4) //(Single source)

		    INSN_1836EB9A1:
		    System.Int32 11 = 11

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (string == 0)
                goto INSN_1836EBA13
            endif
		    ProjectM.Network.NetworkId spellTarget_Target = this.SpellTarget_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, spellTarget_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_1836EBA13:
		    System.Int32 12 = 12

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (string == 0)
                goto INSN_1836EBA85
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_1836EBA85:
		    return
		    throw new System.NullReferenceException()

		    INSN_1836EBAC2:

		    INSN_1836EBAE2:

		    INSN_1836EBB02:

		    INSN_1836EBB22:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_gjdcjbkjj
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 6 = 6
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 6) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

		[instruction error - managed method being called is null]
		System.Int32 5 = 5

		[instruction error - managed method being called is null]

		if (local3 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    if (boolean != False)

		        ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		        this.EntityOwner_Owner = networkId
		    endif
            

		    if (local3 == 0)
                goto INSN_1836EB2C0
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_1836EB2C0
            endif
		    ulong local19 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local19, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.LifeTime_Duration = single

		    INSN_1836EB2C0:

		    if (local3 == 0)
                goto INSN_1836EB2D2
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()
		    this.ProjectileDestroyData_HasHitTarget = boolean3

		    INSN_1836EB2D2:

		    if (local3 == 0)
                goto INSN_1836EB354
            endif

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean4 == False)
                goto INSN_1836EB322
            endif

		    System.Single single2 = netBuffer.ReadFloat()
		    this.SpellMovement_StartPosition = single2

		    System.Single single3 = netBuffer.ReadFloat()
		    this.SpellMovement_StartPosition.y = single3

		    System.Single single4 = netBuffer.ReadFloat()
		    this.SpellMovement_StartPosition.z = single4

		    INSN_1836EB322:

		    if (boolean5 == False)
                goto INSN_1836EB354
            endif

		    System.Single single5 = netBuffer.ReadFloat()
		    this.SpellMovement_TargetPosition = single5

		    System.Single single6 = netBuffer.ReadFloat()
		    this.SpellMovement_TargetPosition.y = single6

		    System.Single single7 = netBuffer.ReadFloat()
		    this.SpellMovement_TargetPosition.z = single7

		    INSN_1836EB354:

		    if (local3 == 0)
                goto INSN_1836EB393
            endif

		    System.Boolean boolean6 = netBuffer.ReadBoolean()

		    if (boolean6 == False)
                goto INSN_1836EB393
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.SpellTarget_Target = networkId2

		    INSN_1836EB393:

		    if ( == 0)
                goto INSN_1836EB403
            endif

		    System.Boolean boolean7 = netBuffer.ReadBoolean()

		    if (boolean7 == False)
                goto INSN_1836EB403
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1836EB403:
		    return


