Type: Snapshot_acgdheedfjf


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acgdheedfjf
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 12 = 12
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
		        ulong local18 = 0

		        if (local18 <= constant30)
		        endif
                
		        System.Object[] local19 = new System.Object[4]

		        if (local19 == 0)
                    goto INSN_183747E48
                endif

		        if (local19 == 0)
                    goto INSN_18374821D
                endif

		        INSN_183747E48:
		        local19[0] = local19

		        if (local19 == 0)
                    goto INSN_183747E9A
                endif

		        if (local19 == 0)
                    goto INSN_18374823D
                endif

		        INSN_183747E9A:
		        local19[1] = local19

		        if (local19 == 0)
                    goto INSN_183747EEA
                endif

		        if (local19 == 0)
                    goto INSN_18374825D
                endif

		        INSN_183747EEA:
		        local19[2] = local19

		        if (local19 == 0)
                    goto INSN_183747F3A
                endif

		        if (local19 == 0)
                    goto INSN_18374827D
                endif

		        INSN_183747F3A:
		        local19[3] = local19

		        System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local19) //(String format, Object[] args)

		        UnityEngine.Debug.LogError(string) //(Object message)

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_183747FA7
                endif

		        INSN_183747FA7:

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_183747FBE
                endif

		        if (local18 <= 10000)
                    goto INSN_183747FC1
                endif

		        INSN_183747FBE:
		        ulong local26 = 0

		        INSN_183747FC1:
		        ulong local28 = 0

		        ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local26, local28, 10000, local29) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)
		    endif
            

		    if (item == 0)
                goto INSN_183748015
            endif
		    System.Boolean projectileDestroyData_HasHitTarget = this.ProjectileDestroyData_HasHitTarget

		    netBuffer.Write(projectileDestroyData_HasHitTarget) //(Boolean value)

		    INSN_183748015:

		    if (item == 0)
                goto INSN_1837480B7
            endif
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_183748097
            endif
		    System.Int32 12 = 12

		    ProjectM.Network.NetworkSync.WriteQuaternion2D()

		    INSN_183748097:

		    if (item == 0)
                goto INSN_1837480B7
            endif
		    System.Int32 2 = 2

		    System.Int32 int32 = netBuffer.WriteRangedInteger()

		    INSN_1837480B7:
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]

		    netBuffer.Write(int32) //(Boolean value)

		    netBuffer.Write(int32) //(Boolean value)

		    if (int32 == 0)
                goto INSN_183748139
            endif

		    netBuffer.Write()
		    System.Single single = this.SpellMovement_StartPosition.y

		    netBuffer.Write(single) //(Single source)
		    System.Single single2 = this.SpellMovement_StartPosition.z

		    netBuffer.Write(single2) //(Single source)

		    INSN_183748139:

		    if (int32 == 0)
                goto INSN_18374816E
            endif

		    netBuffer.Write()
		    System.Single single3 = this.SpellMovement_TargetPosition.y

		    netBuffer.Write(single3) //(Single source)
		    System.Single single4 = this.SpellMovement_TargetPosition.z

		    netBuffer.Write(single4) //(Single source)

		    INSN_18374816E:
		    System.Int32 11 = 11

		    [instruction error - managed method being called is null]

		    netBuffer.Write(int32) //(Boolean value)

		    if (int32 == 0)
                goto INSN_1837481E0
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_1837481E0:
		    return
		    throw new System.NullReferenceException()

		    INSN_18374821D:

		    INSN_18374823D:

		    INSN_18374825D:

		    INSN_18374827D:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acgdheedfjf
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
		        ulong local14 = 0

		        System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local14, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		        this.LifeTime_Duration = single
		    endif
            

		    if (local3 == 0)
                goto INSN_183747A5E
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()
		    this.ProjectileDestroyData_HasHitTarget = boolean2

		    INSN_183747A5E:

		    if (local3 == 0)
                goto INSN_183747AD3
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean3 == False)
                goto INSN_183747ABA
            endif
		    System.Int32 12 = 12

		    Unity.Mathematics.quaternion quaternion = ProjectM.Network.NetworkSync.ReadQuaternion2D()
		    this.RotateOverTimeData_InitialRotation = constant42

		    INSN_183747ABA:

		    if (boolean4 == False)
                goto INSN_183747AD3
            endif
		    ulong local26 = 0
		    System.Int32 2 = 2

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local26, 2) //(Int32 min, Int32 max)
		    this.RotateOverTimeData_RotationType = int32

		    INSN_183747AD3:

		    if (local3 == 0)
                goto INSN_183747B55
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()
		    boolean3 = boolean5

		    System.Boolean boolean6 = netBuffer.ReadBoolean()
		    boolean4 = boolean6

		    if (boolean3 == False)
                goto INSN_183747B23
            endif

		    System.Single single2 = netBuffer.ReadFloat()
		    this.SpellMovement_StartPosition = single2

		    System.Single single3 = netBuffer.ReadFloat()
		    this.SpellMovement_StartPosition.y = single3

		    System.Single single4 = netBuffer.ReadFloat()
		    this.SpellMovement_StartPosition.z = single4

		    INSN_183747B23:

		    if (boolean4 == False)
                goto INSN_183747B55
            endif

		    System.Single single5 = netBuffer.ReadFloat()
		    this.SpellMovement_TargetPosition = single5

		    System.Single single6 = netBuffer.ReadFloat()
		    this.SpellMovement_TargetPosition.y = single6

		    System.Single single7 = netBuffer.ReadFloat()
		    this.SpellMovement_TargetPosition.z = single7

		    INSN_183747B55:

		    if (local3 == 0)
                goto INSN_183747BC3
            endif

		    System.Boolean boolean7 = netBuffer.ReadBoolean()

		    if (boolean7 == False)
                goto INSN_183747BC3
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_183747BC3:
		    return


