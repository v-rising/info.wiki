Type: Snapshot_adbbihgbbcd


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_adbbihgbbcd
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer>& buffer_AbilityGroupSlotBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 93 = 93
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local6 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local10, 22) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 21 = 21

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
		System.Int32 6 = 6

		[instruction error - managed method being called is null]
		System.Int32 7 = 7

		[instruction error - managed method being called is null]
		System.Int32 8 = 8

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

		[instruction error - managed method being called is null]
		System.Int32 13 = 13

		[instruction error - managed method being called is null]
		System.Int32 14 = 14

		[instruction error - managed method being called is null]
		System.Int32 15 = 15

		[instruction error - managed method being called is null]
		System.Int32 16 = 16

		[instruction error - managed method being called is null]
		System.Int32 17 = 17

		[instruction error - managed method being called is null]
		System.Int32 18 = 18

		[instruction error - managed method being called is null]
		System.Int32 19 = 19

		[instruction error - managed method being called is null]
		System.Int32 20 = 20

		[instruction error - managed method being called is null]
		ulong local34 = 0

		if (item != 0)
		    System.Int32 22 = 22

		    [instruction error - managed method being called is null]
		    System.Int32 23 = 23

		    [instruction error - managed method being called is null]
		    System.Int32 24 = 24

		    [instruction error - managed method being called is null]
		    System.Int32 25 = 25

		    [instruction error - managed method being called is null]
		    System.Int32 26 = 26

		    [instruction error - managed method being called is null]
		    System.Int32 27 = 27

		    [instruction error - managed method being called is null]
		    System.Int32 28 = 28

		    [instruction error - managed method being called is null]
		    System.Int32 29 = 29

		    [instruction error - managed method being called is null]
		    System.Int32 30 = 30

		    [instruction error - managed method being called is null]
		    System.Int32 31 = 31

		    [instruction error - managed method being called is null]
		    System.Int32 32 = 32

		    [instruction error - managed method being called is null]
		    System.Int32 33 = 33

		    [instruction error - managed method being called is null]
		    System.Int32 34 = 34

		    [instruction error - managed method being called is null]
		    System.Int32 35 = 35

		    [instruction error - managed method being called is null]
		    System.Int32 36 = 36

		    [instruction error - managed method being called is null]
		    System.Int32 37 = 37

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

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)
		          = this.

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_184F3D933
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastAbility = this.AbilityBar_Shared_CastAbility

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastAbility) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_184F3D933:

		    if (item == 0)
                goto INSN_184F3D97F
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastGroup = this.AbilityBar_Shared_CastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_184F3D97F:

		    if (item == 0)
                goto INSN_184F3D994
            endif

		    netBuffer.Write()

		    INSN_184F3D994:

		    if ( == 0)
                goto INSN_184F3DBD3
            endif
		    System.Single abilityBar_Shared_CastTime = this.AbilityBar_Shared_CastTime

		    if (local34 > abilityBar_Shared_CastTime)
                goto INSN_184F3D9BB
            endif

		    if (abilityBar_Shared_CastTime <= 10)
                goto INSN_184F3DB63
            endif

		    INSN_184F3D9BB:
		    System.Object[] local78 = new System.Object[4]

		    if (local78 == 0)
                goto INSN_184F3DA0F
            endif

		    if (local78 == 0)
                goto INSN_184F406E3
            endif

		    INSN_184F3DA0F:
		    local78[0] = local78
		    System.Single abilityBar_Shared_CastTime2 = this.AbilityBar_Shared_CastTime

		    if (local78 == 0)
                goto INSN_184F3DA64
            endif

		    if (local78 == 0)
                goto INSN_184F40703
            endif

		    INSN_184F3DA64:
		    local78[1] = local78

		    if (local82 == 0)
                goto INSN_184F3DAB6
            endif

		    if (local82 == 0)
                goto INSN_184F40723
            endif

		    INSN_184F3DAB6:
		    local78[2] = local82

		    if (local82 == 0)
                goto INSN_184F3DB08
            endif

		    if (local82 == 0)
                goto INSN_184F40743
            endif

		    INSN_184F3DB08:
		    local78[3] = local82

		    System.String string = System.String.Format("Synced Float '(float)AbilityBar_Shared_CastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local78) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single abilityBar_Shared_CastTime3 = this.AbilityBar_Shared_CastTime

		    INSN_184F3DB63:
		    abilityBar_Shared_CastTime2 = abilityBar_Shared_CastTime3

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_184F3DB77
            endif

		    if (abilityBar_Shared_CastTime3 <= 10)
                goto INSN_184F3DB7B
            endif

		    INSN_184F3DB77:

		    INSN_184F3DB7B:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_184F3DB8E
            endif

		    if (local34 <= 10)
                goto INSN_184F3DB91
            endif

		    INSN_184F3DB8E:
		    ulong local90 = 0

		    INSN_184F3DB91:
		    ulong local91 = 0
		    ulong local92 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local90, local92, 10, local93) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184F3DBD3:
		    ulong local94 = 0

		    if ( == 0)
                goto INSN_184F3DBED
            endif
		    System.Single _Value = this.AbilityBar_Shared_CooldownModifier._Value

		    netBuffer.Write(_Value) //(Single source)

		    INSN_184F3DBED:

		    if ( == 0)
                goto INSN_184F3DE1F
            endif
		    System.Single abilityBar_Shared_GlobalCooldown = this.AbilityBar_Shared_GlobalCooldown

		    if (local34 > abilityBar_Shared_GlobalCooldown)
                goto INSN_184F3DC0C
            endif

		    if (abilityBar_Shared_GlobalCooldown <= 10)
                goto INSN_184F3DDB4
            endif

		    INSN_184F3DC0C:
		    System.Object[] local98 = new System.Object[4]

		    if (local98 == 0)
                goto INSN_184F3DC60
            endif

		    if (local98 == 0)
                goto INSN_184F40769
            endif

		    INSN_184F3DC60:
		    local98[0] = local98
		    System.Single abilityBar_Shared_GlobalCooldown2 = this.AbilityBar_Shared_GlobalCooldown

		    if (local98 == 0)
                goto INSN_184F3DCB5
            endif

		    if (local98 == 0)
                goto INSN_184F40789
            endif

		    INSN_184F3DCB5:
		    local98[1] = local98

		    if (local102 == 0)
                goto INSN_184F3DD07
            endif

		    if (local102 == 0)
                goto INSN_184F407A9
            endif

		    INSN_184F3DD07:
		    local98[2] = local102

		    if (local102 == 0)
                goto INSN_184F3DD59
            endif

		    if (local102 == 0)
                goto INSN_184F407C9
            endif

		    INSN_184F3DD59:
		    local98[3] = local102

		    System.String string2 = System.String.Format("Synced Float '(float)AbilityBar_Shared_GlobalCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local98) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single abilityBar_Shared_GlobalCooldown3 = this.AbilityBar_Shared_GlobalCooldown

		    INSN_184F3DDB4:
		    abilityBar_Shared_GlobalCooldown2 = abilityBar_Shared_GlobalCooldown3

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_184F3DDC8
            endif

		    if (abilityBar_Shared_GlobalCooldown3 <= 10)
                goto INSN_184F3DDCC
            endif

		    INSN_184F3DDC8:

		    INSN_184F3DDCC:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_184F3DDDF
            endif

		    if (local34 <= 10)
                goto INSN_184F3DDE2
            endif

		    INSN_184F3DDDF:
		    ulong local110 = 0

		    INSN_184F3DDE2:
		    ulong local111 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local110, local111, 10, local112) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184F3DE1F:

		    if ( == 0)
                goto INSN_184F3DE34
            endif

		    netBuffer.Write()

		    INSN_184F3DE34:

		    if ( == 0)
                goto INSN_184F3DE49
            endif
		    System.Int32 _Value2 = this.AbilityBar_Shared_LimitAbilityPriority._Value

		    netBuffer.Write(_Value2) //(Int32 source)

		    INSN_184F3DE49:

		    if ( == 0)
                goto INSN_184F3E07B
            endif
		    System.Single abilityBar_Shared_PostCastTime = this.AbilityBar_Shared_PostCastTime

		    if (local34 > abilityBar_Shared_PostCastTime)
                goto INSN_184F3DE68
            endif

		    if (abilityBar_Shared_PostCastTime <= 10)
                goto INSN_184F3E010
            endif

		    INSN_184F3DE68:
		    System.Object[] local118 = new System.Object[4]

		    if (local118 == 0)
                goto INSN_184F3DEBC
            endif

		    if (local118 == 0)
                goto INSN_184F407E9
            endif

		    INSN_184F3DEBC:
		    local118[0] = local118
		    System.Single abilityBar_Shared_PostCastTime2 = this.AbilityBar_Shared_PostCastTime

		    if (local118 == 0)
                goto INSN_184F3DF11
            endif

		    if (local118 == 0)
                goto INSN_184F4080F
            endif

		    INSN_184F3DF11:
		    local118[1] = local118

		    if (local122 == 0)
                goto INSN_184F3DF63
            endif

		    if (local122 == 0)
                goto INSN_184F4082F
            endif

		    INSN_184F3DF63:
		    local118[2] = local122

		    if (local122 == 0)
                goto INSN_184F3DFB5
            endif

		    if (local122 == 0)
                goto INSN_184F4084F
            endif

		    INSN_184F3DFB5:
		    local118[3] = local122

		    System.String string3 = System.String.Format("Synced Float '(float)AbilityBar_Shared_PostCastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local118) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single abilityBar_Shared_PostCastTime3 = this.AbilityBar_Shared_PostCastTime

		    INSN_184F3E010:
		    abilityBar_Shared_PostCastTime2 = abilityBar_Shared_PostCastTime3

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_184F3E024
            endif

		    if (abilityBar_Shared_PostCastTime3 <= 10)
                goto INSN_184F3E028
            endif

		    INSN_184F3E024:

		    INSN_184F3E028:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_184F3E03B
            endif

		    if (local34 <= 10)
                goto INSN_184F3E03E
            endif

		    INSN_184F3E03B:
		    ulong local130 = 0

		    INSN_184F3E03E:
		    ulong local131 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local130, local131, 10, local132) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184F3E07B:

		    if ( == 0)
                goto INSN_184F3E0C9
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_PreviousCastGroup = this.AbilityBar_Shared_PreviousCastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_PreviousCastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean3 = .TryAdd()

		    INSN_184F3E0C9:

		    if ( == 0)
                goto INSN_184F3E0DE
            endif
		    System.Int32 abilityBar_Shared_ServerCastCounter = this.AbilityBar_Shared_ServerCastCounter

		    netBuffer.Write(abilityBar_Shared_ServerCastCounter) //(Int32 source)

		    INSN_184F3E0DE:

		    if ( == 0)
                goto INSN_184F3E0F3
            endif
		    System.Int32 abilityBar_Shared_ServerInterruptCounter = this.AbilityBar_Shared_ServerInterruptCounter

		    netBuffer.Write(abilityBar_Shared_ServerInterruptCounter) //(Int32 source)

		    INSN_184F3E0F3:

		    if ( == 0)
                goto INSN_184F3E10A
            endif
		    System.Single _Value3 = this.AbilityBar_Shared_SpellCooldownModifier._Value

		    netBuffer.Write(_Value3) //(Single source)

		    INSN_184F3E10A:

		    if ( == 0)
                goto INSN_184F3E121
            endif
		    System.Single _Value4 = this.AbilityBar_Shared_TravelCooldownModifier._Value

		    netBuffer.Write(_Value4) //(Single source)

		    INSN_184F3E121:

		    if ( == 0)
                goto INSN_184F3E138
            endif
		    System.Single _Value5 = this.AbilityBar_Shared_WeaponCooldownModifier._Value

		    netBuffer.Write(_Value5) //(Single source)

		    INSN_184F3E138:
		endif
        

		if ( == 0)
            goto INSN_184F3E247
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_184F3E247
        endif

		T item2 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean4 = .TryAdd()

		netBuffer.Write()
		local6 += 1

		System.Int32 length3 = netBuffer.Length

		INSN_184F3E247:

		if (item == 0)
            goto INSN_184F3E3BF
        endif
		System.Int32 38 = 38

		[instruction error - managed method being called is null]
		System.Int32 39 = 39

		[instruction error - managed method being called is null]
		System.Int32 40 = 40

		[instruction error - managed method being called is null]
		System.Int32 41 = 41

		[instruction error - managed method being called is null]

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		if (length3 == 0)
            goto INSN_184F3E2FD
        endif
		System.Int32 1 = 1

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		INSN_184F3E2FD:

		if (length3 == 0)
            goto INSN_184F3E349
        endif
		ProjectM.Network.NetworkId aggroConsumer_AggroTarget = this.AggroConsumer_AggroTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AggroTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_184F3E349:

		if (length3 == 0)
            goto INSN_184F3E39B
        endif
		ProjectM.Network.NetworkId aggroConsumer_AlertTarget = this.AggroConsumer_AlertTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AlertTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean6 = .TryAdd()

		INSN_184F3E39B:

		if (length3 == 0)
            goto INSN_184F3E3BF
        endif
		ulong local176 = 0
		System.Int32 2 = 2

		System.Int32 int322 = netBuffer.WriteRangedInteger()

		INSN_184F3E3BF:
		ulong local179 = 0

		if ( == 0)
            goto INSN_184F3EBD2
        endif
		System.Int32 44 = 44

		[instruction error - managed method being called is null]
		System.Int32 45 = 45

		[instruction error - managed method being called is null]
		length3 = int322

		netBuffer.Write(int322) //(Boolean value)
		int322 = length3

		netBuffer.Write(int322) //(Boolean value)
		System.Boolean aiMove_Shared_HasNextWaypoint = this.AiMove_Shared_HasNextWaypoint

		netBuffer.Write(aiMove_Shared_HasNextWaypoint) //(Boolean value)
		System.Boolean aiMove_Shared_HasWaypoint = this.AiMove_Shared_HasWaypoint

		netBuffer.Write(aiMove_Shared_HasWaypoint) //(Boolean value)

		if (int322 == 0)
            goto INSN_184F3E807
        endif
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint <= 0x3200)
            goto INSN_184F3E607
        endif
		System.Object[] local189 = new System.Object[4]

		if (local189 == 0)
            goto INSN_184F3E4AC
        endif

		if (local189 == 0)
            goto INSN_184F40875
        endif

		INSN_184F3E4AC:
		local189[0] = local189
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint2 = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_184F3E500
        endif

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_184F40895
        endif

		INSN_184F3E500:
		local189[1] = aiMove_Shared_NextWaypoint2

		if (local192 == 0)
            goto INSN_184F3E54F
        endif

		if (local192 == 0)
            goto INSN_184F408B5
        endif

		INSN_184F3E54F:
		local189[2] = local192

		if (local194 == 0)
            goto INSN_184F3E5A2
        endif

		if (local194 == 0)
            goto INSN_184F408D5
        endif

		INSN_184F3E5A2:
		local189[3] = local194

		System.String string4 = System.String.Format("Synced Integer '(int)AiMove_Shared_NextWaypoint.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local189) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint3 = this.AiMove_Shared_NextWaypoint

		INSN_184F3E607:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_adbbihgbbcd
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer> buffer_AbilityGroupSlotBuffer)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 22 = 22
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.NetworkSync.ReadBitsUpTo64()

		[instruction error - managed method being called is null]
		System.Int32 21 = 21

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
		System.Int32 6 = 6

		[instruction error - managed method being called is null]
		System.Int32 7 = 7

		[instruction error - managed method being called is null]
		System.Int32 8 = 8

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

		[instruction error - managed method being called is null]
		System.Int32 13 = 13

		[instruction error - managed method being called is null]
		System.Int32 14 = 14

		[instruction error - managed method being called is null]
		System.Int32 15 = 15

		[instruction error - managed method being called is null]
		System.Int32 16 = 16

		[instruction error - managed method being called is null]
		System.Int32 17 = 17

		[instruction error - managed method being called is null]
		System.Int32 18 = 18

		[instruction error - managed method being called is null]
		System.Int32 19 = 19

		[instruction error - managed method being called is null]
		System.Int32 20 = 20

		[instruction error - managed method being called is null]

		if (local4 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    System.Boolean boolean6 = netBuffer.ReadBoolean()

		    System.Boolean boolean7 = netBuffer.ReadBoolean()

		    System.Boolean boolean8 = netBuffer.ReadBoolean()

		    System.Boolean boolean9 = netBuffer.ReadBoolean()

		    System.Boolean boolean10 = netBuffer.ReadBoolean()

		    System.Boolean boolean11 = netBuffer.ReadBoolean()

		    System.Boolean boolean12 = netBuffer.ReadBoolean()

		    System.Boolean boolean13 = netBuffer.ReadBoolean()

		    System.Boolean boolean14 = netBuffer.ReadBoolean()

		    System.Boolean boolean15 = netBuffer.ReadBoolean()

		    System.Boolean boolean16 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Boolean boolean17 = netBuffer.ReadBoolean()

		        ProjectM.ModifiableBool modifiableBool = ProjectM.ModifiableBool.ForceSet(boolean17) //(Boolean value)
		        this.AbilityBar_Shared_CanCast = modifiableBool
		    endif
            

		    if (boolean2 == False)
                goto INSN_184F3C17E
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastAbility = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184F3C17E:

		    if (boolean3 == False)
                goto INSN_184F3C1DF
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastGroup = networkId2

		    [instruction error - managed method being called is null]
		    ulong local75 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_184F3C1DF:
		    ulong local76 = 0

		    if (boolean4 == False)
                goto INSN_184F3C1F7
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_184F3C1F7:

		    if ( == 0)
                goto INSN_184F3C242
            endif
		    ulong local79 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local79, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_CastTime = single

		    INSN_184F3C242:

		    if ( == 0)
                goto INSN_184F3C272
            endif

		    System.Single single2 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single2) //(Single value)
		    System.UInt16 _Identifier = modifiableFloat._Identifier
		    this.AbilityBar_Shared_CooldownModifier._Identifier = _Identifier

		    INSN_184F3C272:

		    if ( == 0)
                goto INSN_184F3C2B5
            endif
		    ulong local86 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local86, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_GlobalCooldown = single3

		    INSN_184F3C2B5:

		    if ( == 0)
                goto INSN_184F3C2C9
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_InterruptTypes = int32

		    INSN_184F3C2C9:

		    if ( == 0)
                goto INSN_184F3C2F8
            endif

		    System.Int32 int322 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]
		      = int322.
		    this.AbilityBar_Shared_LimitAbilityPriority._Identifier = int322

		    INSN_184F3C2F8:

		    if ( == 0)
                goto INSN_184F3C33B
            endif
		    ulong local93 = 0

		    System.Single single4 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local93, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_PostCastTime = single4

		    INSN_184F3C33B:

		    if ( == 0)
                goto INSN_184F3C398
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_PreviousCastGroup = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184F3C398:

		    if ( == 0)
                goto INSN_184F3C3AC
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerCastCounter = int323

		    INSN_184F3C3AC:

		    if ( == 0)
                goto INSN_184F3C3C0
            endif

		    System.Int32 int324 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerInterruptCounter = int324

		    INSN_184F3C3C0:

		    if ( == 0)
                goto INSN_184F3C3F0
            endif

		    System.Single single5 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.ModifiableFloat.ForceSet(single5) //(Single value)
		    System.UInt16 _Identifier2 = modifiableFloat2._Identifier
		    this.AbilityBar_Shared_SpellCooldownModifier._Identifier = _Identifier2

		    INSN_184F3C3F0:

		    if ( == 0)
                goto INSN_184F3C420
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    single5 = single6

		    ProjectM.ModifiableFloat modifiableFloat3 = ProjectM.ModifiableFloat.ForceSet(single6) //(Single value)
		    System.UInt16 _Identifier3 = modifiableFloat3._Identifier
		    this.AbilityBar_Shared_TravelCooldownModifier._Identifier = _Identifier3

		    INSN_184F3C420:

		    if ( == 0)
                goto INSN_184F3C450
            endif

		    System.Single single7 = netBuffer.ReadFloat()
		    single5 = single7

		    ProjectM.ModifiableFloat modifiableFloat4 = ProjectM.ModifiableFloat.ForceSet(single7) //(Single value)
		    System.UInt16 _Identifier4 = modifiableFloat4._Identifier
		    this.AbilityBar_Shared_WeaponCooldownModifier._Identifier = _Identifier4

		    INSN_184F3C450:
		endif
        

		if ( == 0)
            goto INSN_184F3C554
        endif

		System.Int32 int325 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_AbilityGroupSlotBuffer.Clear()

		if (int325 <= 0)
            goto INSN_184F3C554
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		ulong local127 = 0

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		System.Int32 int326 = networkId4.Add(local127) //(T elem)
		local5 += 1

		INSN_184F3C554:

		if ( == 0)
            goto INSN_184F3C68D
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_184F3C5AD
        endif
		ulong local139 = 0
		System.Int32 1 = 1

		System.Int32 int327 = netBuffer.ReadRangedInteger(local139, 1) //(Int32 min, Int32 max)
		this.AggroConsumer_AggroReason = int327

		INSN_184F3C5AD:

		if (boolean20 == False)
            goto INSN_184F3C60D
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AggroTarget = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184F3C60D:

		if (boolean21 == False)
            goto INSN_184F3C670
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AlertTarget = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184F3C670:

		if (boolean22 == False)
            goto INSN_184F3C68D
        endif
		ulong local152 = 0
		System.Int32 2 = 2

		System.Int32 int328 = netBuffer.ReadRangedInteger(local152, 2) //(Int32 min, Int32 max)
		this.AggroConsumer_DeaggroReason = int328

		INSN_184F3C68D:

		if ( == 0)
            goto INSN_184F3C744
        endif

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		System.Boolean boolean25 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasNextWaypoint = boolean25

		System.Boolean boolean26 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasWaypoint = boolean26

		if (boolean23 == False)
            goto INSN_184F3C70B
        endif
		ulong local163 = 0

		System.Int32 int329 = netBuffer.ReadRangedInteger(local163, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint = int329
		ulong local166 = 0

		System.Int32 int3210 = netBuffer.ReadRangedInteger(local166, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint.y = int3210

		INSN_184F3C70B:

		if (boolean24 == False)
            goto INSN_184F3C744
        endif
		ulong local169 = 0

		System.Int32 int3211 = netBuffer.ReadRangedInteger(local169, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint = int3211
		ulong local172 = 0

		System.Int32 int3212 = netBuffer.ReadRangedInteger(local172, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint.y = int3212

		INSN_184F3C744:

		if ( == 0)
            goto INSN_184F3C7DC
        endif

		System.Boolean boolean27 = netBuffer.ReadBoolean()
		boolean23 = boolean27

		System.Boolean boolean28 = netBuffer.ReadBoolean()
		boolean24 = boolean28

		if (boolean23 == False)
            goto INSN_184F3C7B5
        endif
		ulong local178 = 0

		System.Single single8 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local178, 100, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.BloodConsumeSource_BloodQuality = single8

		INSN_184F3C7B5:

		System.Boolean boolean29 = netBuffer.ReadBoolean()
		this.BloodConsumeSource_CanBeConsumed = boolean29

		if (boolean24 == False)
            goto INSN_184F3C7DC
        endif

		System.Int32 int3213 = netBuffer.ReadInt32()
		this.BloodConsumeSource_UnitBloodType = int3213

		INSN_184F3C7DC:

		if ( == 0)
            goto INSN_184F3C9C9
        endif

		System.Boolean boolean30 = netBuffer.ReadBoolean()
		boolean23 = boolean30

		System.Boolean boolean31 = netBuffer.ReadBoolean()
		boolean24 = boolean31

		System.Boolean boolean32 = netBuffer.ReadBoolean()
		boolean21 = boolean32

		System.Boolean boolean33 = netBuffer.ReadBoolean()
		boolean22 = boolean33

		System.Boolean boolean34 = netBuffer.ReadBoolean()

		System.Boolean boolean35 = netBuffer.ReadBoolean()

		System.Boolean boolean36 = netBuffer.ReadBoolean()

		System.Boolean boolean37 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_184F3C884
        endif

		System.Single single9 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat5 = ProjectM.ModifiableFloat.ForceSet(single9) //(Single value)
		System.UInt16 _Identifier5 = modifiableFloat5._Identifier
		this.DynamicCollision_AgainstPlayers_HardnessThreshold._Identifier = _Identifier5

		INSN_184F3C884:

		if (boolean24 == False)
            goto INSN_184F3C8B9
        endif

		System.Single single10 = netBuffer.ReadFloat()
		single9 = single10

		ProjectM.ModifiableFloat modifiableFloat6 = ProjectM.ModifiableFloat.ForceSet(single10) //(Single value)
		System.UInt16 _Identifier6 = modifiableFloat6._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMax._Identifier = _Identifier6

		INSN_184F3C8B9:

		if (boolean21 == False)
            goto INSN_184F3C8EE
        endif

		System.Single single11 = netBuffer.ReadFloat()
		single9 = single11

		ProjectM.ModifiableFloat modifiableFloat7 = ProjectM.ModifiableFloat.ForceSet(single11) //(Single value)
		System.UInt16 _Identifier7 = modifiableFloat7._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMin._Identifier = _Identifier7

		INSN_184F3C8EE:

		if (boolean22 == False)
            goto INSN_184F3C923
        endif

		System.Single single12 = netBuffer.ReadFloat()
		single9 = single12

		ProjectM.ModifiableFloat modifiableFloat8 = ProjectM.ModifiableFloat.ForceSet(single12) //(Single value)
		System.UInt16 _Identifier8 = modifiableFloat8._Identifier
		this.DynamicCollision_AgainstUnits_HardnessThreshold._Identifier = _Identifier8

		INSN_184F3C923:

		if ( == 0)
            goto INSN_184F3C959
        endif

		System.Single single13 = netBuffer.ReadFloat()
		single9 = single13

		ProjectM.ModifiableFloat modifiableFloat9 = ProjectM.ModifiableFloat.ForceSet(single13) //(Single value)
		System.UInt16 _Identifier9 = modifiableFloat9._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMax._Identifier = _Identifier9

		INSN_184F3C959:

		if ( == 0)
            goto INSN_184F3C98F
        endif

		System.Single single14 = netBuffer.ReadFloat()
		single9 = single14

		ProjectM.ModifiableFloat modifiableFloat10 = ProjectM.ModifiableFloat.ForceSet(single14) //(Single value)
		System.UInt16 _Identifier10 = modifiableFloat10._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMin._Identifier = _Identifier10

		INSN_184F3C98F:

		if ( == 0)
            goto INSN_184F3C9A8
        endif

		System.Single single15 = netBuffer.ReadFloat()
		this.DynamicCollision_AgainstUnits_RadiusVariation = single15

		INSN_184F3C9A8:

		if ( == 0)
            goto INSN_184F3C9C9
        endif

		System.Boolean boolean38 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool2 = ProjectM.ModifiableBool.ForceSet(boolean38) //(Boolean value)
		this.DynamicCollision_IsActive = modifiableBool2

		INSN_184F3C9C9:

		if ( == 0)
            goto INSN_184F3CA0C
        endif

		System.Boolean boolean39 = netBuffer.ReadBoolean()

		if (boolean39 == False)
            goto INSN_184F3CA0C
        endif

		System.Int32 int3214 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3214.
		this.FactionReference_FactionGuid._Identifier = int3214

		INSN_184F3CA0C:

		if ( == 0)
            goto INSN_184F3CB43
        endif

		System.Boolean boolean40 = netBuffer.ReadBoolean()
		boolean23 = boolean40

		System.Boolean boolean41 = netBuffer.ReadBoolean()
		boolean24 = boolean41

		System.Boolean boolean42 = netBuffer.ReadBoolean()
		boolean21 = boolean42

		System.Boolean boolean43 = netBuffer.ReadBoolean()
		boolean22 = boolean43

		System.Boolean boolean44 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean44

		if (boolean23 == False)
            goto INSN_184F3CA91
        endif

		System.Single single16 = netBuffer.ReadFloat()
		single9 = single16

		ProjectM.ModifiableFloat modifiableFloat11 = ProjectM.ModifiableFloat.ForceSet(single16) //(Single value)
		System.UInt16 _Identifier11 = modifiableFloat11._Identifier
		this.Health_MaxHealth._Identifier = _Identifier11

		INSN_184F3CA91:

		if (boolean24 == False)
            goto INSN_184F3CAE2
        endif
		ulong local258 = 0

		System.Single single17 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local258, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single17

		INSN_184F3CAE2:

		if (boolean21 == False)
            goto INSN_184F3CAFA
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_184F3CAFA:

		if (boolean22 == False)
            goto INSN_184F3CB43
        endif
		ulong local263 = 0

		System.Single single18 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local263, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single18

		INSN_184F3CB43:

		if ( == 0)
            goto INSN_184F3CB7A
        endif

		System.Boolean boolean45 = netBuffer.ReadBoolean()

		if (boolean45 == False)
            goto INSN_184F3CB7A
        endif

		System.Boolean boolean46 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool3 = ProjectM.ModifiableBool.ForceSet(boolean46) //(Boolean value)
		this.Height_DisableCorrection = modifiableBool3

		INSN_184F3CB7A:

		if ( == 0)
            goto INSN_184F3CB9F
        endif

		System.Boolean boolean47 = netBuffer.ReadBoolean()

		if (boolean47 == False)
            goto INSN_184F3CB9F
        endif

		System.Byte byte = netBuffer.ReadByte()
		this.HybridModelSeed_Seed = byte

		INSN_184F3CB9F:

		if ( == 0)
            goto INSN_184F3CBB6
        endif

		System.Boolean boolean48 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean48

		INSN_184F3CBB6:

		if ( == 0)
            goto INSN_184F3CBE5
        endif

		System.Boolean boolean49 = netBuffer.ReadBoolean()

		if (boolean49 == False)
            goto INSN_184F3CBE5
        endif

		System.Boolean boolean50 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool4 = ProjectM.ModifiableBool.ForceSet(boolean50) //(Boolean value)
		this.IsSpellControlled_Value = modifiableBool4

		INSN_184F3CBE5:

		if ( == 0)
            goto INSN_184F3CC42
        endif

		System.Boolean boolean51 = netBuffer.ReadBoolean()

		if (boolean51 == False)
            goto INSN_184F3CC42
        endif
		ulong local285 = 0

		System.Single single19 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local285, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.LifeTime_Duration = single19

		INSN_184F3CC42:

		if ( == 0)
            goto INSN_184F3CCA1
        endif

		System.Boolean boolean52 = netBuffer.ReadBoolean()
		boolean23 = boolean52

		System.Boolean boolean53 = netBuffer.ReadBoolean()
		boolean24 = boolean53

		if (boolean23 == False)
            goto INSN_184F3CC81
        endif

		System.Boolean boolean54 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool5 = ProjectM.ModifiableBool.ForceSet(boolean54) //(Boolean value)
		this.MapCollision_FlyOnly = modifiableBool5

		INSN_184F3CC81:

		if (boolean24 == False)
            goto INSN_184F3CCA1
        endif

		System.Boolean boolean55 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool6 = ProjectM.ModifiableBool.ForceSet(boolean55) //(Boolean value)
		this.MapCollision_IsActive = modifiableBool6

		INSN_184F3CCA1:

		if ( == 0)
            goto INSN_184F3CD15
        endif

		System.Boolean boolean56 = netBuffer.ReadBoolean()
		boolean23 = boolean56

		System.Boolean boolean57 = netBuffer.ReadBoolean()
		boolean24 = boolean57

		if (boolean23 == False)
            goto INSN_184F3CCE0
        endif

		System.Boolean boolean58 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool7 = ProjectM.ModifiableBool.ForceSet(boolean58) //(Boolean value)
		this.Movement_CanMove = modifiableBool7

		INSN_184F3CCE0:

		if (boolean24 == False)
            goto INSN_184F3CD15
        endif

		System.Single single20 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat12 = ProjectM.ModifiableFloat.ForceSet(single20) //(Single value)
		System.UInt16 _Identifier12 = modifiableFloat12._Identifier
		this.Movement_Speed._Identifier = _Identifier12

		INSN_184F3CD15:

		if ( == 0)
            goto INSN_184F3CED3
        endif

		System.Boolean boolean59 = netBuffer.ReadBoolean()
		boolean23 = boolean59

		System.Boolean boolean60 = netBuffer.ReadBoolean()
		boolean24 = boolean60

		System.Boolean boolean61 = netBuffer.ReadBoolean()
		boolean21 = boolean61

		System.Boolean boolean62 = netBuffer.ReadBoolean()
		boolean22 = boolean62

		System.Boolean boolean63 = netBuffer.ReadBoolean()

		System.Boolean boolean64 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_184F3CD86
        endif

		System.Double double3 = netBuffer.ReadDouble()

		INSN_184F3CD86:

		if (boolean24 == False)
            goto INSN_184F3CDDB
        endif
		System.Int32 12 = 12

		Unity.Mathematics.float2 float2 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, True) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.NetworkInterpolated_Shared_Movement = double3
		this.NetworkInterpolated_Shared_Movement.y = single20

		INSN_184F3CDDB:

		if (boolean21 == False)
            goto INSN_184F3CE29
        endif
		ulong local329 = 0

		System.Single single21 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local329, 15, 3) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.NetworkInterpolated_Shared_ServerMoveVelocity = single21

		INSN_184F3CE29:

		if (boolean22 == False)
            goto INSN_184F3CE54
        endif

		System.Single single22 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition = single22

		System.Single single23 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition.y = single23

		INSN_184F3CE54:

		if ( == 0)
            goto INSN_184F3CE96
        endif
		System.Int32 12 = 12

		Unity.Mathematics.quaternion quaternion = ProjectM.Network.NetworkSync.ReadQuaternion2D()
		this.NetworkInterpolated_Shared_ServerRotation = constant221

		INSN_184F3CE96:

		if ( == 0)
            goto INSN_184F3CEC2
        endif

		System.Single single24 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity = single24

		System.Single single25 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity.y = single25

		INSN_184F3CEC2:

		System.Boolean boolean65 = netBuffer.ReadBoolean()
		this.NetworkInterpolated_Shared_Simulate = boolean65

		INSN_184F3CED3:

		if ( == 0)
            goto INSN_184F3CF78
        endif

		System.Boolean boolean66 = netBuffer.ReadBoolean()
		boolean23 = boolean66

		System.Boolean boolean67 = netBuffer.ReadBoolean()
		boolean24 = boolean67

		System.Boolean boolean68 = netBuffer.ReadBoolean()
		boolean21 = boolean68

		if (boolean23 == False)
            goto INSN_184F3CF24
        endif

		System.Boolean boolean69 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool8 = ProjectM.ModifiableBool.ForceSet(boolean69) //(Boolean value)
		this.Stealthable_IsStealthed = modifiableBool8

		INSN_184F3CF24:

		if (boolean24 == False)
            goto INSN_184F3CF44
        endif

		System.Boolean boolean70 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool9 = ProjectM.ModifiableBool.ForceSet(boolean70) //(Boolean value)
		this.Stealthable_ModelInvisible = modifiableBool9

		INSN_184F3CF44:

		if (boolean21 == False)
            goto INSN_184F3CF78
        endif

		System.Int32 int3215 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3215.
		this.Stealthable_StealthBushId._Identifier = int3215

		INSN_184F3CF78:

		if ( == 0)
            goto INSN_184F3D128
        endif

		System.Boolean boolean71 = netBuffer.ReadBoolean()
		boolean23 = boolean71

		System.Boolean boolean72 = netBuffer.ReadBoolean()
		boolean24 = boolean72

		System.Boolean boolean73 = netBuffer.ReadBoolean()
		boolean21 = boolean73

		System.Boolean boolean74 = netBuffer.ReadBoolean()
		boolean22 = boolean74

		System.Boolean boolean75 = netBuffer.ReadBoolean()

		System.Boolean boolean76 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_184F3D026
        endif
		ulong local374 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float22 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local374) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_AimDirection = single25
		this.TargetDirection_AimDirection.z = local329

		INSN_184F3D026:

		if (boolean24 == False)
            goto INSN_184F3D046
        endif

		System.Boolean boolean77 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool10 = ProjectM.ModifiableBool.ForceSet(boolean77) //(Boolean value)
		this.TargetDirection_CanRotate = modifiableBool10

		INSN_184F3D046:

		if (boolean21 == False)
            goto INSN_184F3D091
        endif
		ulong local380 = 0
		ulong local381 = 0

		System.Single single26 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local381, 5000, local380) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.TargetDirection_DefaultRotationSpeed = single26

		INSN_184F3D091:

		if (boolean22 == False)
            goto INSN_184F3D0E6
        endif
		ulong local385 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float23 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local385) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_Direction = single26
		this.TargetDirection_Direction.z = local381

		INSN_184F3D0E6:

		if ( == 0)
            goto INSN_184F3D107
        endif

		System.Boolean boolean78 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool11 = ProjectM.ModifiableBool.ForceSet(boolean78) //(Boolean value)
		this.TargetDirection_ForceRotateTowardsMovement = modifiableBool11

		INSN_184F3D107:

		if ( == 0)
            goto INSN_184F3D128
        endif

		System.Boolean boolean79 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool12 = ProjectM.ModifiableBool.ForceSet(boolean79) //(Boolean value)
		this.TargetDirection_RotateTowardsMouse = modifiableBool12

		INSN_184F3D128:


