Type: Snapshot_idjfhgckc


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_idjfhgckc
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 10 = 10
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local7 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local9 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local9, 1) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]

		if (item != 0)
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
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)
		        System.Object[] local30 = new System.Object[4]

		        if (local30 != 0)

		            if (local30 == 0)
                        goto INSN_183C916CA
                    endif
		        endif
                
		        local30[0] = local30

		        if (local30 == 0)
                    goto INSN_183C9119C
                endif

		        if (local30 == 0)
                    goto INSN_183C916EA
                endif

		        INSN_183C9119C:
		        local30[1] = local30

		        if (local30 == 0)
                    goto INSN_183C911EC
                endif

		        if (local30 == 0)
                    goto INSN_183C9170A
                endif

		        INSN_183C911EC:
		        local30[2] = local30

		        if (local30 == 0)
                    goto INSN_183C9123C
                endif

		        if (local30 == 0)
                    goto INSN_183C9172A
                endif

		        INSN_183C9123C:
		        local30[3] = local30

		        System.String string = System.String.Format("Synced Float '(float)ScrollingCombatTextMessage_BloodQuality' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local30) //(String format, Object[] args)

		        UnityEngine.Debug.LogError(string) //(Object message)

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_183C912AE
                endif

		        INSN_183C912AE:

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_183C912C5
                endif

		        INSN_183C912C5:

		        ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, -1, -1, 100, local38) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)
		    endif
            

		    if (item == 0)
                goto INSN_183C9133F
            endif

		    netBuffer.Write()
		    System.Single single = this.ScrollingCombatTextMessage_OverrideColor.y

		    netBuffer.Write(single) //(Single source)
		    System.Single single2 = this.ScrollingCombatTextMessage_OverrideColor.z

		    netBuffer.Write(single2) //(Single source)

		    INSN_183C9133F:

		    if (item == 0)
                goto INSN_183C91353
            endif

		    ProjectM.Network.SyncGuid.SerializeGuid()

		    INSN_183C91353:

		    if (item == 0)
                goto INSN_183C91388
            endif

		    netBuffer.Write()
		    System.Single single3 = this.ScrollingCombatTextMessage_Position.y

		    netBuffer.Write(single3) //(Single source)
		    System.Single single4 = this.ScrollingCombatTextMessage_Position.z

		    netBuffer.Write(single4) //(Single source)

		    INSN_183C91388:
		    ProjectM.Network.NetworkId scrollingCombatTextMessage_Source = this.ScrollingCombatTextMessage_Source

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, scrollingCombatTextMessage_Source) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    netBuffer.Write()
		    ProjectM.Network.NetworkId scrollingCombatTextMessage_Target = this.ScrollingCombatTextMessage_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, scrollingCombatTextMessage_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    netBuffer.Write()
		    System.Single scrollingCombatTextMessage_Value = this.ScrollingCombatTextMessage_Value

		    if (scrollingCombatTextMessage_Value <= 6000)
                goto INSN_183C9161B
            endif
		    System.Object[] local65 = new System.Object[4]

		    if (local65 == 0)
                goto INSN_183C914CD
            endif

		    if (local65 == 0)
                goto INSN_183C9174A
            endif

		    INSN_183C914CD:
		    local65[0] = local65

		    if (local65 == 0)
                goto INSN_183C91520
            endif

		    if (local65 == 0)
                goto INSN_183C91770
            endif

		    INSN_183C91520:
		    local65[1] = local65

		    if (local65 == 0)
                goto INSN_183C91570
            endif

		    if (local65 == 0)
                goto INSN_183C91790
            endif

		    INSN_183C91570:
		    local65[2] = local65

		    if (local65 == 0)
                goto INSN_183C915C0
            endif

		    if (local65 == 0)
                goto INSN_183C917B0
            endif

		    INSN_183C915C0:
		    local65[3] = local65

		    System.String string2 = System.String.Format("Synced Float '(float)ScrollingCombatTextMessage_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local65) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single scrollingCombatTextMessage_Value2 = this.ScrollingCombatTextMessage_Value

		    INSN_183C9161B:
		    local67 = scrollingCombatTextMessage_Value2

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_183C9162E
            endif

		    if (scrollingCombatTextMessage_Value2 <= 6000)
                goto INSN_183C91631
            endif

		    INSN_183C9162E:

		    INSN_183C91631:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_183C91645
            endif

		    INSN_183C91645:

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, -6000, -6000, 6000, local75) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_183C916CA:

		INSN_183C916EA:

		INSN_183C9170A:

		INSN_183C9172A:

		INSN_183C9174A:

		INSN_183C91770:

		INSN_183C91790:

		INSN_183C917B0:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_idjfhgckc
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 1) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]

		if (local3 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    System.Boolean boolean6 = netBuffer.ReadBoolean()

		    System.Boolean boolean7 = netBuffer.ReadBoolean()

		    System.Boolean boolean8 = netBuffer.ReadBoolean()

		    System.Boolean boolean9 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, -1, 100, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		        this.ScrollingCombatTextMessage_BloodQuality = single
		    endif
            

		    if (boolean2 == False)
                goto INSN_183C90C63
            endif

		    System.Single single2 = netBuffer.ReadFloat()
		    this.ScrollingCombatTextMessage_OverrideColor = single2

		    System.Single single3 = netBuffer.ReadFloat()
		    this.ScrollingCombatTextMessage_OverrideColor.y = single3

		    System.Single single4 = netBuffer.ReadFloat()
		    this.ScrollingCombatTextMessage_OverrideColor.z = single4

		    INSN_183C90C63:

		    if (boolean3 == False)
                goto INSN_183C90C7F
            endif

		    System.Guid guid = ProjectM.Network.SyncGuid.DeserializeGuid()
		    this.ScrollingCombatTextMessage_OverrideLocalizedText = constant27

		    INSN_183C90C7F:

		    if (boolean4 == False)
                goto INSN_183C90CB9
            endif

		    System.Single single5 = netBuffer.ReadFloat()
		    this.ScrollingCombatTextMessage_Position = single5

		    System.Single single6 = netBuffer.ReadFloat()
		    this.ScrollingCombatTextMessage_Position.y = single6

		    System.Single single7 = netBuffer.ReadFloat()
		    this.ScrollingCombatTextMessage_Position.z = single7

		    INSN_183C90CB9:

		    if (boolean5 == False)
                goto INSN_183C90D22
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.ScrollingCombatTextMessage_Source = networkId

		    [instruction error - managed method being called is null]
		    ulong local46 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_183C90D22:
		    ulong local47 = 0

		    if ( == 0)
                goto INSN_183C90D3C
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()
		    this.ScrollingCombatTextMessage_SourceObjectType = int32

		    INSN_183C90D3C:

		    if ( == 0)
                goto INSN_183C90D9A
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.ScrollingCombatTextMessage_Target = networkId2

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_183C90D9A:

		    if ( == 0)
                goto INSN_183C90DB6
            endif

		    System.Int32 int322 = netBuffer.ReadInt32()
		    this.ScrollingCombatTextMessage_Type = int322

		    INSN_183C90DB6:

		    if ( == 0)
                goto INSN_183C90E03
            endif

		    System.Single single8 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, -6000, 6000, 1) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.ScrollingCombatTextMessage_Value = single8

		    INSN_183C90E03:
		endif
        
		return


