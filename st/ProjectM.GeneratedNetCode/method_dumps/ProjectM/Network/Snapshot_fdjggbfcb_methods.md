Type: Snapshot_fdjggbfcb


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_fdjggbfcb
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 9 = 9
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local4, local10, 4) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 4 = 4

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item != 0)
		        ulong local18 = 0

		        if (local18 <= constant37)
		        endif
                
		        System.Object[] local19 = new System.Object[4]
		        ProjectM.PrefabGUID prefabGUID = data.PrefabGUID

		        if (local19 == 0)
                    goto INSN_18380D134
                endif

		        if (local19 == 0)
                    goto INSN_18380D46A
                endif

		        INSN_18380D134:
		        local19[0] = local19

		        if (local19 == 0)
                    goto INSN_18380D188
                endif

		        if (local19 == 0)
                    goto INSN_18380D48A
                endif

		        INSN_18380D188:
		        local19[1] = local19

		        if (local23 == 0)
                    goto INSN_18380D1DA
                endif

		        if (local23 == 0)
                    goto INSN_18380D4AA
                endif

		        INSN_18380D1DA:
		        local19[2] = local23

		        if (local23 == 0)
                    goto INSN_18380D22C
                endif

		        if (local23 == 0)
                    goto INSN_18380D4CA
                endif

		        INSN_18380D22C:
		        local19[3] = local23

		        System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local19) //(String format, Object[] args)

		        UnityEngine.Debug.LogError(string) //(Object message)

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_18380D299
                endif

		        INSN_18380D299:

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_18380D2B0
                endif

		        if (local18 <= 10000)
                    goto INSN_18380D2B3
                endif

		        INSN_18380D2B0:
		        ulong local30 = 0

		        INSN_18380D2B3:
		        ulong local32 = 0

		        ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local30, local32, 10000, local33) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)
		    endif
            

		    if (item == 0)
                goto INSN_18380D307
            endif
		    System.Boolean projectileDestroyData_HasHitTarget = this.ProjectileDestroyData_HasHitTarget

		    netBuffer.Write(projectileDestroyData_HasHitTarget) //(Boolean value)

		    INSN_18380D307:

		    if (item == 0)
                goto INSN_18380D3BE
            endif
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_18380D389
            endif

		    netBuffer.Write()
		    System.Single single = this.SpellMovement_StartPosition.y

		    netBuffer.Write(single) //(Single source)
		    System.Single single2 = this.SpellMovement_StartPosition.z

		    netBuffer.Write(single2) //(Single source)

		    INSN_18380D389:

		    if (item == 0)
                goto INSN_18380D3BE
            endif

		    netBuffer.Write()
		    System.Single single3 = this.SpellMovement_TargetPosition.y

		    netBuffer.Write(single3) //(Single source)
		    System.Single single4 = this.SpellMovement_TargetPosition.z

		    netBuffer.Write(single4) //(Single source)

		    INSN_18380D3BE:

		    if (item == 0)
                goto INSN_18380D430
            endif
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_18380D430
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_18380D430:
		    return
		    throw new System.NullReferenceException()

		    INSN_18380D46A:

		    INSN_18380D48A:

		    INSN_18380D4AA:

		    INSN_18380D4CA:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_fdjggbfcb
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 4 = 4
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 4) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]

		if (local3 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    if (boolean != False)
		        ulong local13 = 0

		        System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local13, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		        this.LifeTime_Duration = single
		    endif
            

		    if (local3 == 0)
                goto INSN_18380CDC7
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()
		    this.ProjectileDestroyData_HasHitTarget = boolean2

		    INSN_18380CDC7:

		    if (local3 == 0)
                goto INSN_18380CE49
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean3 == False)
                goto INSN_18380CE17
            endif

		    System.Single single2 = netBuffer.ReadFloat()
		    this.SpellMovement_StartPosition = single2

		    System.Single single3 = netBuffer.ReadFloat()
		    this.SpellMovement_StartPosition.y = single3

		    System.Single single4 = netBuffer.ReadFloat()
		    this.SpellMovement_StartPosition.z = single4

		    INSN_18380CE17:

		    if (boolean4 == False)
                goto INSN_18380CE49
            endif

		    System.Single single5 = netBuffer.ReadFloat()
		    this.SpellMovement_TargetPosition = single5

		    System.Single single6 = netBuffer.ReadFloat()
		    this.SpellMovement_TargetPosition.y = single6

		    System.Single single7 = netBuffer.ReadFloat()
		    this.SpellMovement_TargetPosition.z = single7

		    INSN_18380CE49:

		    if (local3 == 0)
                goto INSN_18380CEB3
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean5 == False)
                goto INSN_18380CEB3
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_18380CEB3:
		    return


