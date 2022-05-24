Type: Snapshot_adgeikeeie


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_adgeikeeie
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer>& buffer_AbilityGroupSlotBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 87 = 87
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local6 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local10, 20) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 19 = 19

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
		ulong local32 = 0

		if (item != 0)
		    System.Int32 20 = 20

		    [instruction error - managed method being called is null]
		    System.Int32 21 = 21

		    [instruction error - managed method being called is null]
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
                goto INSN_1835E9587
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastAbility = this.AbilityBar_Shared_CastAbility

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastAbility) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_1835E9587:

		    if (item == 0)
                goto INSN_1835E95D3
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastGroup = this.AbilityBar_Shared_CastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_1835E95D3:

		    if (item == 0)
                goto INSN_1835E95E8
            endif

		    netBuffer.Write()

		    INSN_1835E95E8:

		    if ( == 0)
                goto INSN_1835E9827
            endif
		    System.Single abilityBar_Shared_CastTime = this.AbilityBar_Shared_CastTime

		    if (local32 > abilityBar_Shared_CastTime)
                goto INSN_1835E960F
            endif

		    if (abilityBar_Shared_CastTime <= 10)
                goto INSN_1835E97B7
            endif

		    INSN_1835E960F:
		    System.Object[] local76 = new System.Object[4]

		    if (local76 == 0)
                goto INSN_1835E9663
            endif

		    if (local76 == 0)
                goto INSN_1835EC055
            endif

		    INSN_1835E9663:
		    local76[0] = local76
		    System.Single abilityBar_Shared_CastTime2 = this.AbilityBar_Shared_CastTime

		    if (local76 == 0)
                goto INSN_1835E96B8
            endif

		    if (local76 == 0)
                goto INSN_1835EC075
            endif

		    INSN_1835E96B8:
		    local76[1] = local76

		    if (local80 == 0)
                goto INSN_1835E970A
            endif

		    if (local80 == 0)
                goto INSN_1835EC095
            endif

		    INSN_1835E970A:
		    local76[2] = local80

		    if (local80 == 0)
                goto INSN_1835E975C
            endif

		    if (local80 == 0)
                goto INSN_1835EC0B5
            endif

		    INSN_1835E975C:
		    local76[3] = local80

		    System.String string = System.String.Format("Synced Float '(float)AbilityBar_Shared_CastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local76) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single abilityBar_Shared_CastTime3 = this.AbilityBar_Shared_CastTime

		    INSN_1835E97B7:
		    abilityBar_Shared_CastTime2 = abilityBar_Shared_CastTime3

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_1835E97CB
            endif

		    if (abilityBar_Shared_CastTime3 <= 10)
                goto INSN_1835E97CF
            endif

		    INSN_1835E97CB:

		    INSN_1835E97CF:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_1835E97E2
            endif

		    if (local32 <= 10)
                goto INSN_1835E97E5
            endif

		    INSN_1835E97E2:
		    ulong local88 = 0

		    INSN_1835E97E5:
		    ulong local89 = 0
		    ulong local90 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local88, local90, 10, local91) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1835E9827:
		    ulong local92 = 0

		    if ( == 0)
                goto INSN_1835E9841
            endif
		    System.Single _Value = this.AbilityBar_Shared_CooldownModifier._Value

		    netBuffer.Write(_Value) //(Single source)

		    INSN_1835E9841:

		    if ( == 0)
                goto INSN_1835E9A72
            endif
		    System.Single abilityBar_Shared_GlobalCooldown = this.AbilityBar_Shared_GlobalCooldown

		    if (local32 > abilityBar_Shared_GlobalCooldown)
                goto INSN_1835E985F
            endif

		    if (abilityBar_Shared_GlobalCooldown <= 10)
                goto INSN_1835E9A07
            endif

		    INSN_1835E985F:
		    System.Object[] local96 = new System.Object[4]

		    if (local96 == 0)
                goto INSN_1835E98B3
            endif

		    if (local96 == 0)
                goto INSN_1835EC0DB
            endif

		    INSN_1835E98B3:
		    local96[0] = local96
		    System.Single abilityBar_Shared_GlobalCooldown2 = this.AbilityBar_Shared_GlobalCooldown

		    if (local96 == 0)
                goto INSN_1835E9908
            endif

		    if (local96 == 0)
                goto INSN_1835EC0FB
            endif

		    INSN_1835E9908:
		    local96[1] = local96

		    if (local100 == 0)
                goto INSN_1835E995A
            endif

		    if (local100 == 0)
                goto INSN_1835EC11B
            endif

		    INSN_1835E995A:
		    local96[2] = local100

		    if (local100 == 0)
                goto INSN_1835E99AC
            endif

		    if (local100 == 0)
                goto INSN_1835EC13B
            endif

		    INSN_1835E99AC:
		    local96[3] = local100

		    System.String string2 = System.String.Format("Synced Float '(float)AbilityBar_Shared_GlobalCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local96) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single abilityBar_Shared_GlobalCooldown3 = this.AbilityBar_Shared_GlobalCooldown

		    INSN_1835E9A07:
		    abilityBar_Shared_GlobalCooldown2 = abilityBar_Shared_GlobalCooldown3

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_1835E9A1B
            endif

		    if (abilityBar_Shared_GlobalCooldown3 <= 10)
                goto INSN_1835E9A1F
            endif

		    INSN_1835E9A1B:

		    INSN_1835E9A1F:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_1835E9A32
            endif

		    if (local32 <= 10)
                goto INSN_1835E9A35
            endif

		    INSN_1835E9A32:
		    ulong local108 = 0

		    INSN_1835E9A35:
		    ulong local109 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local108, local109, 10, local110) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1835E9A72:

		    if ( == 0)
                goto INSN_1835E9A86
            endif

		    netBuffer.Write()

		    INSN_1835E9A86:

		    if ( == 0)
                goto INSN_1835E9A9A
            endif
		    System.Int32 _Value2 = this.AbilityBar_Shared_LimitAbilityPriority._Value

		    netBuffer.Write(_Value2) //(Int32 source)

		    INSN_1835E9A9A:

		    if ( == 0)
                goto INSN_1835E9CCB
            endif
		    System.Single abilityBar_Shared_PostCastTime = this.AbilityBar_Shared_PostCastTime

		    if (local32 > abilityBar_Shared_PostCastTime)
                goto INSN_1835E9AB8
            endif

		    if (abilityBar_Shared_PostCastTime <= 10)
                goto INSN_1835E9C60
            endif

		    INSN_1835E9AB8:
		    System.Object[] local116 = new System.Object[4]

		    if (local116 == 0)
                goto INSN_1835E9B0C
            endif

		    if (local116 == 0)
                goto INSN_1835EC15B
            endif

		    INSN_1835E9B0C:
		    local116[0] = local116
		    System.Single abilityBar_Shared_PostCastTime2 = this.AbilityBar_Shared_PostCastTime

		    if (local116 == 0)
                goto INSN_1835E9B61
            endif

		    if (local116 == 0)
                goto INSN_1835EC181
            endif

		    INSN_1835E9B61:
		    local116[1] = local116

		    if (local120 == 0)
                goto INSN_1835E9BB3
            endif

		    if (local120 == 0)
                goto INSN_1835EC1A1
            endif

		    INSN_1835E9BB3:
		    local116[2] = local120

		    if (local120 == 0)
                goto INSN_1835E9C05
            endif

		    if (local120 == 0)
                goto INSN_1835EC1C1
            endif

		    INSN_1835E9C05:
		    local116[3] = local120

		    System.String string3 = System.String.Format("Synced Float '(float)AbilityBar_Shared_PostCastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local116) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single abilityBar_Shared_PostCastTime3 = this.AbilityBar_Shared_PostCastTime

		    INSN_1835E9C60:
		    abilityBar_Shared_PostCastTime2 = abilityBar_Shared_PostCastTime3

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_1835E9C74
            endif

		    if (abilityBar_Shared_PostCastTime3 <= 10)
                goto INSN_1835E9C78
            endif

		    INSN_1835E9C74:

		    INSN_1835E9C78:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_1835E9C8B
            endif

		    if (local32 <= 10)
                goto INSN_1835E9C8E
            endif

		    INSN_1835E9C8B:
		    ulong local128 = 0

		    INSN_1835E9C8E:
		    ulong local129 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local128, local129, 10, local130) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1835E9CCB:

		    if ( == 0)
                goto INSN_1835E9D18
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_PreviousCastGroup = this.AbilityBar_Shared_PreviousCastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_PreviousCastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean3 = .TryAdd()

		    INSN_1835E9D18:

		    if ( == 0)
                goto INSN_1835E9D2C
            endif
		    System.Int32 abilityBar_Shared_ServerCastCounter = this.AbilityBar_Shared_ServerCastCounter

		    netBuffer.Write(abilityBar_Shared_ServerCastCounter) //(Int32 source)

		    INSN_1835E9D2C:

		    if ( == 0)
                goto INSN_1835E9D40
            endif
		    System.Int32 abilityBar_Shared_ServerInterruptCounter = this.AbilityBar_Shared_ServerInterruptCounter

		    netBuffer.Write(abilityBar_Shared_ServerInterruptCounter) //(Int32 source)

		    INSN_1835E9D40:

		    if ( == 0)
                goto INSN_1835E9D56
            endif
		    System.Single _Value3 = this.AbilityBar_Shared_SpellCooldownModifier._Value

		    netBuffer.Write(_Value3) //(Single source)

		    INSN_1835E9D56:

		    if ( == 0)
                goto INSN_1835E9D6D
            endif
		    System.Single _Value4 = this.AbilityBar_Shared_TravelCooldownModifier._Value

		    netBuffer.Write(_Value4) //(Single source)

		    INSN_1835E9D6D:

		    if ( == 0)
                goto INSN_1835E9D84
            endif
		    System.Single _Value5 = this.AbilityBar_Shared_WeaponCooldownModifier._Value

		    netBuffer.Write(_Value5) //(Single source)

		    INSN_1835E9D84:
		endif
        

		if ( == 0)
            goto INSN_1835E9E97
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_1835E9E97
        endif

		T item2 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean4 = .TryAdd()

		netBuffer.Write()
		local6 += 1

		System.Int32 length3 = netBuffer.Length

		INSN_1835E9E97:

		if (item == 0)
            goto INSN_1835EA00F
        endif
		System.Int32 36 = 36

		[instruction error - managed method being called is null]
		System.Int32 37 = 37

		[instruction error - managed method being called is null]
		System.Int32 38 = 38

		[instruction error - managed method being called is null]
		System.Int32 39 = 39

		[instruction error - managed method being called is null]

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		if (length3 == 0)
            goto INSN_1835E9F4D
        endif
		System.Int32 1 = 1

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		INSN_1835E9F4D:

		if (length3 == 0)
            goto INSN_1835E9F99
        endif
		ProjectM.Network.NetworkId aggroConsumer_AggroTarget = this.AggroConsumer_AggroTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AggroTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_1835E9F99:

		if (length3 == 0)
            goto INSN_1835E9FEB
        endif
		ProjectM.Network.NetworkId aggroConsumer_AlertTarget = this.AggroConsumer_AlertTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AlertTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean6 = .TryAdd()

		INSN_1835E9FEB:

		if (length3 == 0)
            goto INSN_1835EA00F
        endif
		ulong local174 = 0
		System.Int32 2 = 2

		System.Int32 int322 = netBuffer.WriteRangedInteger()

		INSN_1835EA00F:
		ulong local177 = 0

		if ( == 0)
            goto INSN_1835EA821
        endif
		System.Int32 42 = 42

		[instruction error - managed method being called is null]
		System.Int32 43 = 43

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
            goto INSN_1835EA456
        endif
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint <= 0x3200)
            goto INSN_1835EA256
        endif
		System.Object[] local187 = new System.Object[4]

		if (local187 == 0)
            goto INSN_1835EA0FB
        endif

		if (local187 == 0)
            goto INSN_1835EC1E7
        endif

		INSN_1835EA0FB:
		local187[0] = local187
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint2 = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_1835EA14F
        endif

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_1835EC207
        endif

		INSN_1835EA14F:
		local187[1] = aiMove_Shared_NextWaypoint2

		if (local190 == 0)
            goto INSN_1835EA19E
        endif

		if (local190 == 0)
            goto INSN_1835EC227
        endif

		INSN_1835EA19E:
		local187[2] = local190

		if (local192 == 0)
            goto INSN_1835EA1F1
        endif

		if (local192 == 0)
            goto INSN_1835EC247
        endif

		INSN_1835EA1F1:
		local187[3] = local192

		System.String string4 = System.String.Format("Synced Integer '(int)AiMove_Shared_NextWaypoint.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local187) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint3 = this.AiMove_Shared_NextWaypoint

		INSN_1835EA256:
		ulong local197 = 0

		System.Int32 int323 = netBuffer.WriteRangedInteger(local197, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)
		System.Int32 int324 = this.AiMove_Shared_NextWaypoint.y

		if (int324 <= 0x3200)
            goto INSN_1835EA437
        endif
		System.Object[] local200 = new System.Object[4]

		if (local200 == 0)
            goto INSN_1835EA2DC
        endif

		INSN_1835EA2DC:
		local200[0] = local200
		System.Int32 int325 = this.AiMove_Shared_NextWaypoint.y

		if (int325 == 0)
            goto INSN_1835EA330
        endif

		if (int325 == 0)
            goto INSN_1835EC287
        endif

		INSN_1835EA330:
		local200[1] = int325

		if (local203 == 0)
            goto INSN_1835EA37F
        endif

		if (local203 == 0)
            goto INSN_1835EC2A7
        endif

		INSN_1835EA37F:
		local200[2] = local203

		if (local205 == 0)
            goto INSN_1835EA3D2
        endif

		if (local205 == 0)
            goto INSN_1835EC2C7
        endif

		INSN_1835EA3D2:
		local200[3] = local205

		System.String string5 = System.String.Format("Synced Integer '(int)AiMove_Shared_NextWaypoint.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local200) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string5) //(Object message)
		System.Int32 int326 = this.AiMove_Shared_NextWaypoint.y

		INSN_1835EA437:
		ulong local210 = 0

		System.Int32 int327 = netBuffer.WriteRangedInteger(local210, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)

		INSN_1835EA456:

		if (length3 == 0)
            goto INSN_1835EA821
        endif
		Unity.Mathematics.int2 aiMove_Shared_Waypoint = this.AiMove_Shared_Waypoint

		if (aiMove_Shared_Waypoint <= 0x3200)
            goto INSN_1835EA621
        endif
		System.Object[] local213 = new System.Object[4]

		if (local213 == 0)
            goto INSN_1835EA4C6
        endif

		if (local213 == 0)
            goto INSN_1835EC2E7
        endif

		INSN_1835EA4C6:
		local213[0] = local213
		Unity.Mathematics.int2 aiMove_Shared_Waypoint2 = this.AiMove_Shared_Waypoint

		if (aiMove_Shared_Waypoint2 == 0)
            goto INSN_1835EA51A
        endif

		if (aiMove_Shared_Waypoint2 == 0)
            goto INSN_1835EC313
        endif

		INSN_1835EA51A:
		local213[1] = aiMove_Shared_Waypoint2

		if (local216 == 0)
            goto INSN_1835EA569
        endif

		if (local216 == 0)
            goto INSN_1835EC333
        endif

		INSN_1835EA569:
		local213[2] = local216

		if (local218 == 0)
            goto INSN_1835EA5BC
        endif

		if (local218 == 0)
            goto INSN_1835EC353
        endif

		INSN_1835EA5BC:
		local213[3] = local218

		System.String string6 = System.String.Format("Synced Integer '(int)AiMove_Shared_Waypoint.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local213) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string6) //(Object message)
		Unity.Mathematics.int2 aiMove_Shared_Waypoint3 = this.AiMove_Shared_Waypoint

		INSN_1835EA621:
		ulong local223 = 0

		System.Int32 int328 = netBuffer.WriteRangedInteger(local223, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)
		System.Int32 int329 = this.AiMove_Shared_Waypoint.y

		if (int329 <= 0x3200)
            goto INSN_1835EA802
        endif
		System.Object[] local226 = new System.Object[4]

		if (local226 == 0)
            goto INSN_1835EA6A7
        endif

		if (local226 == 0)
            goto INSN_1835EC373
        endif

		INSN_1835EA6A7:
		local226[0] = local226
		System.Int32 int3210 = this.AiMove_Shared_Waypoint.y

		if (int3210 == 0)
            goto INSN_1835EA6FB
        endif

		if (int3210 == 0)
            goto INSN_1835EC393
        endif

		INSN_1835EA6FB:
		local226[1] = int3210

		if (local229 == 0)
            goto INSN_1835EA74A
        endif

		if (local229 == 0)
            goto INSN_1835EC3B3
        endif

		INSN_1835EA74A:
		local226[2] = local229

		if (local231 == 0)
            goto INSN_1835EA79D
        endif

		if (local231 == 0)
            goto INSN_1835EC3D3
        endif

		INSN_1835EA79D:
		local226[3] = local231

		System.String string7 = System.String.Format("Synced Integer '(int)AiMove_Shared_Waypoint.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local226) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string7) //(Object message)
		System.Int32 int3211 = this.AiMove_Shared_Waypoint.y

		INSN_1835EA802:
		ulong local236 = 0

		System.Int32 int3212 = netBuffer.WriteRangedInteger(local236, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)

		INSN_1835EA821:

		if ( == 0)
            goto INSN_1835EAA10
        endif
		System.Int32 44 = 44

		[instruction error - managed method being called is null]
		System.Int32 45 = 45

		[instruction error - managed method being called is null]
		System.Int32 46 = 46

		[instruction error - managed method being called is null]
		length3 = int3212
		System.Int32 47 = 47

		[instruction error - managed method being called is null]
		System.Int32 48 = 48

		[instruction error - managed method being called is null]
		System.Int32 49 = 49

		[instruction error - managed method being called is null]
		System.Int32 50 = 50

		[instruction error - managed method being called is null]
		System.Int32 51 = 51

		[instruction error - managed method being called is null]

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)
		int3212 = length3

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)

		if (int3212 == 0)
            goto INSN_1835EA962
        endif
		System.Single _Value6 = this.DynamicCollision_AgainstPlayers_HardnessThreshold._Value

		netBuffer.Write(_Value6) //(Single source)

		INSN_1835EA962:

		if (int3212 == 0)
            goto INSN_1835EA97A
        endif
		System.Single _Value7 = this.DynamicCollision_AgainstPlayers_PushStrengthMax._Value

		netBuffer.Write(_Value7) //(Single source)

		INSN_1835EA97A:

		if (length3 == 0)
            goto INSN_1835EA992
        endif
		System.Single _Value8 = this.DynamicCollision_AgainstPlayers_PushStrengthMin._Value

		netBuffer.Write(_Value8) //(Single source)

		INSN_1835EA992:

		if (int3212 == 0)
            goto INSN_1835EA9AA
        endif
		System.Single _Value9 = this.DynamicCollision_AgainstUnits_HardnessThreshold._Value

		netBuffer.Write(_Value9) //(Single source)

		INSN_1835EA9AA:

		if ( == 0)
            goto INSN_1835EA9C3
        endif
		System.Single _Value10 = this.DynamicCollision_AgainstUnits_PushStrengthMax._Value

		netBuffer.Write(_Value10) //(Single source)

		INSN_1835EA9C3:

		if ( == 0)
            goto INSN_1835EA9DD
        endif
		System.Single _Value11 = this.DynamicCollision_AgainstUnits_PushStrengthMin._Value

		netBuffer.Write(_Value11) //(Single source)

		INSN_1835EA9DD:

		if ( == 0)
            goto INSN_1835EA9F7
        endif
		System.Single dynamicCollision_AgainstUnits_RadiusVariation = this.DynamicCollision_AgainstUnits_RadiusVariation

		netBuffer.Write(dynamicCollision_AgainstUnits_RadiusVariation) //(Single source)

		INSN_1835EA9F7:

		if ( == 0)
            goto INSN_1835EAA10
        endif
		System.Boolean _Value12 = this.DynamicCollision_IsActive._Value

		netBuffer.Write(_Value12) //(Boolean value)

		INSN_1835EAA10:

		if ( == 0)
            goto INSN_1835EAA4D
        endif
		System.Int32 52 = 52

		[instruction error - managed method being called is null]

		netBuffer.Write(int3212) //(Boolean value)

		if (int3212 == 0)
            goto INSN_1835EAA4D
        endif

		netBuffer.Write()

		INSN_1835EAA4D:

		if ( == 0)
            goto INSN_1835EAFA9
        endif
		System.Int32 54 = 54

		[instruction error - managed method being called is null]
		System.Int32 55 = 55

		[instruction error - managed method being called is null]
		System.Int32 56 = 56

		[instruction error - managed method being called is null]
		length3 = int3212
		System.Int32 57 = 57

		[instruction error - managed method being called is null]

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)
		int3212 = length3

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)
		System.Boolean health_IsDead = this.Health_IsDead

		netBuffer.Write(health_IsDead) //(Boolean value)

		if (int3212 == 0)
            goto INSN_1835EAB0E
        endif
		System.Single _Value13 = this.Health_MaxHealth._Value

		netBuffer.Write(_Value13) //(Single source)

		INSN_1835EAB0E:

		if (int3212 == 0)
            goto INSN_1835EAD54
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local32 > health_MaxRecoveryHealth)
            goto INSN_1835EAB37
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_1835EACE5
        endif

		INSN_1835EAB37:
		System.Object[] local287 = new System.Object[4]

		if (local287 == 0)
            goto INSN_1835EAB8B
        endif

		if (local287 == 0)
            goto INSN_1835EC3F3
        endif

		INSN_1835EAB8B:
		local287[0] = local287
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		if (local287 == 0)
            goto INSN_1835EABE3
        endif

		if (local287 == 0)
            goto INSN_1835EC41F
        endif

		INSN_1835EABE3:
		local287[1] = local287

		if (local291 == 0)
            goto INSN_1835EAC35
        endif

		if (local291 == 0)
            goto INSN_1835EC43F
        endif

		INSN_1835EAC35:
		local287[2] = local291

		if (local291 == 0)
            goto INSN_1835EAC87
        endif

		if (local291 == 0)
            goto INSN_1835EC45F
        endif

		INSN_1835EAC87:
		local287[3] = local291

		System.String string8 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local287) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string8) //(Object message)
		System.Single health_MaxRecoveryHealth3 = this.Health_MaxRecoveryHealth

		INSN_1835EACE5:
		health_MaxRecoveryHealth2 = health_MaxRecoveryHealth3

		[instruction error - managed method being called is null]

		if (string8 != 0)
            goto INSN_1835EACF9
        endif

		if (health_MaxRecoveryHealth3 <= 100000)
            goto INSN_1835EACFD
        endif

		INSN_1835EACF9:

		INSN_1835EACFD:

		[instruction error - managed method being called is null]

		if (string8 != 0)
            goto INSN_1835EAD10
        endif

		if (local32 <= 100000)
            goto INSN_1835EAD13
        endif

		INSN_1835EAD10:

		INSN_1835EAD13:

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local32, local32, 100000, local300) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_1835EAD54:

		if (length3 == 0)
            goto INSN_1835EAD6C
        endif

		netBuffer.Write(local32) //(Double source)

		INSN_1835EAD6C:

		if (int3212 == 0)
            goto INSN_1835EAFA9
        endif
		System.Single health_Value = this.Health_Value

		if (local32 > health_Value)
            goto INSN_1835EAD8C
        endif

		if (health_Value <= 100000)
            goto INSN_1835EAF3A
        endif

		INSN_1835EAD8C:
		System.Object[] local303 = new System.Object[4]

		if (local303 == 0)
            goto INSN_1835EADE0
        endif

		if (local303 == 0)
            goto INSN_1835EC47F
        endif

		INSN_1835EADE0:
		local303[0] = local303
		System.Single health_Value2 = this.Health_Value

		if (local303 == 0)
            goto INSN_1835EAE38
        endif

		if (local303 == 0)
            goto INSN_1835EC4A5
        endif

		INSN_1835EAE38:
		local303[1] = local303

		if (local307 == 0)
            goto INSN_1835EAE8A
        endif

		if (local307 == 0)
            goto INSN_1835EC4C5
        endif

		INSN_1835EAE8A:
		local303[2] = local307

		if (local307 == 0)
            goto INSN_1835EAEDC
        endif

		if (local307 == 0)
            goto INSN_1835EC4E5
        endif

		INSN_1835EAEDC:
		local303[3] = local307

		System.String string9 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local303) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string9) //(Object message)
		System.Single health_Value3 = this.Health_Value

		INSN_1835EAF3A:
		health_Value2 = health_Value3

		[instruction error - managed method being called is null]

		if (string9 != 0)
            goto INSN_1835EAF4E
        endif

		if (health_Value3 <= 100000)
            goto INSN_1835EAF52
        endif

		INSN_1835EAF4E:

		INSN_1835EAF52:

		[instruction error - managed method being called is null]

		if (string9 != 0)
            goto INSN_1835EAF65
        endif

		if (local32 <= 100000)
            goto INSN_1835EAF68
        endif

		INSN_1835EAF65:

		INSN_1835EAF68:

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local32, local32, 100000, local316) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_1835EAFA9:

		if ( == 0)
            goto INSN_1835EAFE7
        endif
		System.Int32 58 = 58

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string9 == 0)
            goto INSN_1835EAFE7
        endif
		System.Boolean _Value14 = this.Height_DisableCorrection._Value

		netBuffer.Write(_Value14) //(Boolean value)

		INSN_1835EAFE7:

		if ( == 0)
            goto INSN_1835EB025
        endif
		System.Int32 59 = 59

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string9 == 0)
            goto INSN_1835EB025
        endif
		System.Boolean _Value15 = this.IsSpellControlled_Value._Value

		netBuffer.Write(_Value15) //(Boolean value)

		INSN_1835EB025:

		if ( == 0)
            goto INSN_1835EB296
        endif
		System.Int32 60 = 60

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string9 == 0)
            goto INSN_1835EB296
        endif
		System.Single lifeTime_Duration = this.LifeTime_Duration

		if (local32 > lifeTime_Duration)
            goto INSN_1835EB079
        endif

		if (lifeTime_Duration <= 10000)
            goto INSN_1835EB227
        endif

		INSN_1835EB079:
		System.Object[] local328 = new System.Object[4]

		if (local328 == 0)
            goto INSN_1835EB0CD
        endif

		if (local328 == 0)
            goto INSN_1835EC505
        endif

		INSN_1835EB0CD:
		local328[0] = local328
		System.Single lifeTime_Duration2 = this.LifeTime_Duration

		if (local328 == 0)
            goto INSN_1835EB125
        endif

		if (local328 == 0)
            goto INSN_1835EC52B
        endif

		INSN_1835EB125:
		local328[1] = local328

		if (local332 == 0)
            goto INSN_1835EB177
        endif

		if (local332 == 0)
            goto INSN_1835EC54B
        endif

		INSN_1835EB177:
		local328[2] = local332

		if (local332 == 0)
            goto INSN_1835EB1C9
        endif

		if (local332 == 0)
            goto INSN_1835EC56B
        endif

		INSN_1835EB1C9:
		local328[3] = local332

		System.String string10 = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local328) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string10) //(Object message)
		System.Single lifeTime_Duration3 = this.LifeTime_Duration

		INSN_1835EB227:
		lifeTime_Duration2 = lifeTime_Duration3

		[instruction error - managed method being called is null]

		if (string10 != 0)
            goto INSN_1835EB23B
        endif

		if (lifeTime_Duration3 <= 10000)
            goto INSN_1835EB23F
        endif

		INSN_1835EB23B:

		INSN_1835EB23F:

		[instruction error - managed method being called is null]

		if (string10 != 0)
            goto INSN_1835EB252
        endif

		if (local32 <= 10000)
            goto INSN_1835EB255
        endif

		INSN_1835EB252:

		INSN_1835EB255:

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local32, local32, 10000, local341) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_1835EB296:

		if ( == 0)
            goto INSN_1835EB30F
        endif
		System.Int32 61 = 61

		[instruction error - managed method being called is null]
		System.Int32 62 = 62

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		if (string10 == 0)
            goto INSN_1835EB2F8
        endif
		System.Boolean _Value16 = this.MapCollision_FlyOnly._Value

		netBuffer.Write(_Value16) //(Boolean value)

		INSN_1835EB2F8:

		if (string10 == 0)
            goto INSN_1835EB30F
        endif
		System.Boolean _Value17 = this.MapCollision_IsActive._Value

		netBuffer.Write(_Value17) //(Boolean value)

		INSN_1835EB30F:

		if ( == 0)
            goto INSN_1835EB389
        endif
		System.Int32 63 = 63

		[instruction error - managed method being called is null]
		System.Int32 64 = 64

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		if (string10 == 0)
            goto INSN_1835EB371
        endif
		System.Boolean _Value18 = this.Movement_CanMove._Value

		netBuffer.Write(_Value18) //(Boolean value)

		INSN_1835EB371:

		if (string10 == 0)
            goto INSN_1835EB389
        endif
		System.Single _Value19 = this.Movement_Speed._Value

		netBuffer.Write(_Value19) //(Single source)

		INSN_1835EB389:

		if ( == 0)
            goto INSN_1835EB7AE
        endif
		System.Int32 65 = 65

		[instruction error - managed method being called is null]
		System.Int32 66 = 66

		[instruction error - managed method being called is null]
		System.Int32 67 = 67

		[instruction error - managed method being called is null]
		System.Int32 68 = 68

		[instruction error - managed method being called is null]
		System.Int32 69 = 69

		[instruction error - managed method being called is null]
		System.Int32 70 = 70

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (string10 == 0)
            goto INSN_1835EB480
        endif

		netBuffer.Write(_Value19) //(Double source)

		INSN_1835EB480:

		if (string10 == 0)
            goto INSN_1835EB4C4
        endif

		ProjectM.Network.NetworkSync.WriteDirection2D()

		INSN_1835EB4C4:

		if (string10 == 0)
            goto INSN_1835EB70A
        endif
		System.Single networkInterpolated_Shared_ServerMoveVelocity = this.NetworkInterpolated_Shared_ServerMoveVelocity

		if (local32 > networkInterpolated_Shared_ServerMoveVelocity)
            goto INSN_1835EB4ED
        endif

		if (networkInterpolated_Shared_ServerMoveVelocity <= 15)
            goto INSN_1835EB69B
        endif

		INSN_1835EB4ED:
		System.Object[] local373 = new System.Object[4]
		ProjectM.PrefabGUID prefabGUID = data.PrefabGUID

		if (local373 == 0)
            goto INSN_1835EB543
        endif

		if (local373 == 0)
            goto INSN_1835EC58B
        endif

		INSN_1835EB543:
		local373[0] = local373
		System.Single networkInterpolated_Shared_ServerMoveVelocity2 = this.NetworkInterpolated_Shared_ServerMoveVelocity

		if (local373 == 0)
            goto INSN_1835EB59B
        endif

		if (local373 == 0)
            goto INSN_1835EC5B1
        endif

		INSN_1835EB59B:
		local373[1] = local373

		if (local377 == 0)
            goto INSN_1835EB5ED
        endif

		if (local377 == 0)
            goto INSN_1835EC5D1
        endif

		INSN_1835EB5ED:
		local373[2] = local377

		if (local378 == 0)
            goto INSN_1835EB63D
        endif

		if (local378 == 0)
            goto INSN_1835EC5F1
        endif

		INSN_1835EB63D:
		local373[3] = local378



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_adgeikeeie
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer> buffer_AbilityGroupSlotBuffer)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 20 = 20
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.NetworkSync.ReadBitsUpTo64()

		[instruction error - managed method being called is null]
		System.Int32 19 = 19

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
                goto INSN_1835E7EC8
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastAbility = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1835E7EC8:

		    if (boolean3 == False)
                goto INSN_1835E7F29
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastGroup = networkId2

		    [instruction error - managed method being called is null]
		    ulong local73 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_1835E7F29:
		    ulong local74 = 0

		    if (boolean4 == False)
                goto INSN_1835E7F41
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_1835E7F41:

		    if ( == 0)
                goto INSN_1835E7F8C
            endif
		    ulong local77 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local77, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_CastTime = single

		    INSN_1835E7F8C:

		    if ( == 0)
                goto INSN_1835E7FBC
            endif

		    System.Single single2 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single2) //(Single value)
		    System.UInt16 _Identifier = modifiableFloat._Identifier
		    this.AbilityBar_Shared_CooldownModifier._Identifier = _Identifier

		    INSN_1835E7FBC:

		    if ( == 0)
                goto INSN_1835E7FFF
            endif
		    ulong local84 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local84, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_GlobalCooldown = single3

		    INSN_1835E7FFF:

		    if ( == 0)
                goto INSN_1835E8013
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_InterruptTypes = int32

		    INSN_1835E8013:

		    if ( == 0)
                goto INSN_1835E8042
            endif

		    System.Int32 int322 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]
		      = int322.
		    this.AbilityBar_Shared_LimitAbilityPriority._Identifier = int322

		    INSN_1835E8042:

		    if ( == 0)
                goto INSN_1835E8085
            endif
		    ulong local91 = 0

		    System.Single single4 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local91, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_PostCastTime = single4

		    INSN_1835E8085:

		    if ( == 0)
                goto INSN_1835E80E2
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_PreviousCastGroup = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1835E80E2:

		    if ( == 0)
                goto INSN_1835E80F6
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerCastCounter = int323

		    INSN_1835E80F6:

		    if ( == 0)
                goto INSN_1835E810A
            endif

		    System.Int32 int324 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerInterruptCounter = int324

		    INSN_1835E810A:

		    if ( == 0)
                goto INSN_1835E813A
            endif

		    System.Single single5 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.ModifiableFloat.ForceSet(single5) //(Single value)
		    System.UInt16 _Identifier2 = modifiableFloat2._Identifier
		    this.AbilityBar_Shared_SpellCooldownModifier._Identifier = _Identifier2

		    INSN_1835E813A:

		    if ( == 0)
                goto INSN_1835E816A
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    single5 = single6

		    ProjectM.ModifiableFloat modifiableFloat3 = ProjectM.ModifiableFloat.ForceSet(single6) //(Single value)
		    System.UInt16 _Identifier3 = modifiableFloat3._Identifier
		    this.AbilityBar_Shared_TravelCooldownModifier._Identifier = _Identifier3

		    INSN_1835E816A:

		    if ( == 0)
                goto INSN_1835E819A
            endif

		    System.Single single7 = netBuffer.ReadFloat()
		    single5 = single7

		    ProjectM.ModifiableFloat modifiableFloat4 = ProjectM.ModifiableFloat.ForceSet(single7) //(Single value)
		    System.UInt16 _Identifier4 = modifiableFloat4._Identifier
		    this.AbilityBar_Shared_WeaponCooldownModifier._Identifier = _Identifier4

		    INSN_1835E819A:
		endif
        

		if ( == 0)
            goto INSN_1835E82A4
        endif

		System.Int32 int325 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_AbilityGroupSlotBuffer.Clear()

		if (int325 <= 0)
            goto INSN_1835E82A4
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		ulong local125 = 0

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		System.Int32 int326 = networkId4.Add(local125) //(T elem)
		local5 += 1

		INSN_1835E82A4:

		if ( == 0)
            goto INSN_1835E83DD
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_1835E82FD
        endif
		ulong local137 = 0
		System.Int32 1 = 1

		System.Int32 int327 = netBuffer.ReadRangedInteger(local137, 1) //(Int32 min, Int32 max)
		this.AggroConsumer_AggroReason = int327

		INSN_1835E82FD:

		if (boolean20 == False)
            goto INSN_1835E835D
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AggroTarget = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1835E835D:

		if (boolean21 == False)
            goto INSN_1835E83C0
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AlertTarget = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1835E83C0:

		if (boolean22 == False)
            goto INSN_1835E83DD
        endif
		ulong local150 = 0
		System.Int32 2 = 2

		System.Int32 int328 = netBuffer.ReadRangedInteger(local150, 2) //(Int32 min, Int32 max)
		this.AggroConsumer_DeaggroReason = int328

		INSN_1835E83DD:

		if ( == 0)
            goto INSN_1835E8494
        endif

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		System.Boolean boolean25 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasNextWaypoint = boolean25

		System.Boolean boolean26 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasWaypoint = boolean26

		if (boolean23 == False)
            goto INSN_1835E845B
        endif
		ulong local161 = 0

		System.Int32 int329 = netBuffer.ReadRangedInteger(local161, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint = int329
		ulong local164 = 0

		System.Int32 int3210 = netBuffer.ReadRangedInteger(local164, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint.y = int3210

		INSN_1835E845B:

		if (boolean24 == False)
            goto INSN_1835E8494
        endif
		ulong local167 = 0

		System.Int32 int3211 = netBuffer.ReadRangedInteger(local167, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint = int3211
		ulong local170 = 0

		System.Int32 int3212 = netBuffer.ReadRangedInteger(local170, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint.y = int3212

		INSN_1835E8494:

		if ( == 0)
            goto INSN_1835E8681
        endif

		System.Boolean boolean27 = netBuffer.ReadBoolean()
		boolean23 = boolean27

		System.Boolean boolean28 = netBuffer.ReadBoolean()
		boolean24 = boolean28

		System.Boolean boolean29 = netBuffer.ReadBoolean()
		boolean21 = boolean29

		System.Boolean boolean30 = netBuffer.ReadBoolean()
		boolean22 = boolean30

		System.Boolean boolean31 = netBuffer.ReadBoolean()

		System.Boolean boolean32 = netBuffer.ReadBoolean()

		System.Boolean boolean33 = netBuffer.ReadBoolean()

		System.Boolean boolean34 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_1835E853C
        endif

		System.Single single8 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat5 = ProjectM.ModifiableFloat.ForceSet(single8) //(Single value)
		System.UInt16 _Identifier5 = modifiableFloat5._Identifier
		this.DynamicCollision_AgainstPlayers_HardnessThreshold._Identifier = _Identifier5

		INSN_1835E853C:

		if (boolean24 == False)
            goto INSN_1835E8571
        endif

		System.Single single9 = netBuffer.ReadFloat()
		single8 = single9

		ProjectM.ModifiableFloat modifiableFloat6 = ProjectM.ModifiableFloat.ForceSet(single9) //(Single value)
		System.UInt16 _Identifier6 = modifiableFloat6._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMax._Identifier = _Identifier6

		INSN_1835E8571:

		if (boolean21 == False)
            goto INSN_1835E85A6
        endif

		System.Single single10 = netBuffer.ReadFloat()
		single8 = single10

		ProjectM.ModifiableFloat modifiableFloat7 = ProjectM.ModifiableFloat.ForceSet(single10) //(Single value)
		System.UInt16 _Identifier7 = modifiableFloat7._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMin._Identifier = _Identifier7

		INSN_1835E85A6:

		if (boolean22 == False)
            goto INSN_1835E85DB
        endif

		System.Single single11 = netBuffer.ReadFloat()
		single8 = single11

		ProjectM.ModifiableFloat modifiableFloat8 = ProjectM.ModifiableFloat.ForceSet(single11) //(Single value)
		System.UInt16 _Identifier8 = modifiableFloat8._Identifier
		this.DynamicCollision_AgainstUnits_HardnessThreshold._Identifier = _Identifier8

		INSN_1835E85DB:

		if ( == 0)
            goto INSN_1835E8611
        endif

		System.Single single12 = netBuffer.ReadFloat()
		single8 = single12

		ProjectM.ModifiableFloat modifiableFloat9 = ProjectM.ModifiableFloat.ForceSet(single12) //(Single value)
		System.UInt16 _Identifier9 = modifiableFloat9._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMax._Identifier = _Identifier9

		INSN_1835E8611:

		if ( == 0)
            goto INSN_1835E8647
        endif

		System.Single single13 = netBuffer.ReadFloat()
		single8 = single13

		ProjectM.ModifiableFloat modifiableFloat10 = ProjectM.ModifiableFloat.ForceSet(single13) //(Single value)
		System.UInt16 _Identifier10 = modifiableFloat10._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMin._Identifier = _Identifier10

		INSN_1835E8647:

		if ( == 0)
            goto INSN_1835E8660
        endif

		System.Single single14 = netBuffer.ReadFloat()
		this.DynamicCollision_AgainstUnits_RadiusVariation = single14

		INSN_1835E8660:

		if ( == 0)
            goto INSN_1835E8681
        endif

		System.Boolean boolean35 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool2 = ProjectM.ModifiableBool.ForceSet(boolean35) //(Boolean value)
		this.DynamicCollision_IsActive = modifiableBool2

		INSN_1835E8681:

		if ( == 0)
            goto INSN_1835E86C4
        endif

		System.Boolean boolean36 = netBuffer.ReadBoolean()

		if (boolean36 == False)
            goto INSN_1835E86C4
        endif

		System.Int32 int3213 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3213.
		this.FactionReference_FactionGuid._Identifier = int3213

		INSN_1835E86C4:

		if ( == 0)
            goto INSN_1835E87FB
        endif

		System.Boolean boolean37 = netBuffer.ReadBoolean()
		boolean23 = boolean37

		System.Boolean boolean38 = netBuffer.ReadBoolean()
		boolean24 = boolean38

		System.Boolean boolean39 = netBuffer.ReadBoolean()
		boolean21 = boolean39

		System.Boolean boolean40 = netBuffer.ReadBoolean()
		boolean22 = boolean40

		System.Boolean boolean41 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean41

		if (boolean23 == False)
            goto INSN_1835E8749
        endif

		System.Single single15 = netBuffer.ReadFloat()
		single8 = single15

		ProjectM.ModifiableFloat modifiableFloat11 = ProjectM.ModifiableFloat.ForceSet(single15) //(Single value)
		System.UInt16 _Identifier11 = modifiableFloat11._Identifier
		this.Health_MaxHealth._Identifier = _Identifier11

		INSN_1835E8749:

		if (boolean24 == False)
            goto INSN_1835E879A
        endif
		ulong local245 = 0

		System.Single single16 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local245, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single16

		INSN_1835E879A:

		if (boolean21 == False)
            goto INSN_1835E87B2
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_1835E87B2:

		if (boolean22 == False)
            goto INSN_1835E87FB
        endif
		ulong local250 = 0

		System.Single single17 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local250, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single17

		INSN_1835E87FB:

		if ( == 0)
            goto INSN_1835E8832
        endif

		System.Boolean boolean42 = netBuffer.ReadBoolean()

		if (boolean42 == False)
            goto INSN_1835E8832
        endif

		System.Boolean boolean43 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool3 = ProjectM.ModifiableBool.ForceSet(boolean43) //(Boolean value)
		this.Height_DisableCorrection = modifiableBool3

		INSN_1835E8832:

		if ( == 0)
            goto INSN_1835E8861
        endif

		System.Boolean boolean44 = netBuffer.ReadBoolean()

		if (boolean44 == False)
            goto INSN_1835E8861
        endif

		System.Boolean boolean45 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool4 = ProjectM.ModifiableBool.ForceSet(boolean45) //(Boolean value)
		this.IsSpellControlled_Value = modifiableBool4

		INSN_1835E8861:

		if ( == 0)
            goto INSN_1835E88BE
        endif

		System.Boolean boolean46 = netBuffer.ReadBoolean()

		if (boolean46 == False)
            goto INSN_1835E88BE
        endif
		ulong local266 = 0

		System.Single single18 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local266, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.LifeTime_Duration = single18

		INSN_1835E88BE:

		if ( == 0)
            goto INSN_1835E891D
        endif

		System.Boolean boolean47 = netBuffer.ReadBoolean()
		boolean23 = boolean47

		System.Boolean boolean48 = netBuffer.ReadBoolean()
		boolean24 = boolean48

		if (boolean23 == False)
            goto INSN_1835E88FD
        endif

		System.Boolean boolean49 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool5 = ProjectM.ModifiableBool.ForceSet(boolean49) //(Boolean value)
		this.MapCollision_FlyOnly = modifiableBool5

		INSN_1835E88FD:

		if (boolean24 == False)
            goto INSN_1835E891D
        endif

		System.Boolean boolean50 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool6 = ProjectM.ModifiableBool.ForceSet(boolean50) //(Boolean value)
		this.MapCollision_IsActive = modifiableBool6

		INSN_1835E891D:

		if ( == 0)
            goto INSN_1835E8991
        endif

		System.Boolean boolean51 = netBuffer.ReadBoolean()
		boolean23 = boolean51

		System.Boolean boolean52 = netBuffer.ReadBoolean()
		boolean24 = boolean52

		if (boolean23 == False)
            goto INSN_1835E895C
        endif

		System.Boolean boolean53 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool7 = ProjectM.ModifiableBool.ForceSet(boolean53) //(Boolean value)
		this.Movement_CanMove = modifiableBool7

		INSN_1835E895C:

		if (boolean24 == False)
            goto INSN_1835E8991
        endif

		System.Single single19 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat12 = ProjectM.ModifiableFloat.ForceSet(single19) //(Single value)
		System.UInt16 _Identifier12 = modifiableFloat12._Identifier
		this.Movement_Speed._Identifier = _Identifier12

		INSN_1835E8991:

		if ( == 0)
            goto INSN_1835E8B4F
        endif

		System.Boolean boolean54 = netBuffer.ReadBoolean()
		boolean23 = boolean54

		System.Boolean boolean55 = netBuffer.ReadBoolean()
		boolean24 = boolean55

		System.Boolean boolean56 = netBuffer.ReadBoolean()
		boolean21 = boolean56

		System.Boolean boolean57 = netBuffer.ReadBoolean()
		boolean22 = boolean57

		System.Boolean boolean58 = netBuffer.ReadBoolean()

		System.Boolean boolean59 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_1835E8A02
        endif

		System.Double double3 = netBuffer.ReadDouble()

		INSN_1835E8A02:

		if (boolean24 == False)
            goto INSN_1835E8A57
        endif
		System.Int32 12 = 12

		Unity.Mathematics.float2 float2 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, True) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.NetworkInterpolated_Shared_Movement = double3
		this.NetworkInterpolated_Shared_Movement.y = single19

		INSN_1835E8A57:

		if (boolean21 == False)
            goto INSN_1835E8AA5
        endif
		ulong local310 = 0

		System.Single single20 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local310, 15, 3) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.NetworkInterpolated_Shared_ServerMoveVelocity = single20

		INSN_1835E8AA5:

		if (boolean22 == False)
            goto INSN_1835E8AD0
        endif

		System.Single single21 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition = single21

		System.Single single22 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition.y = single22

		INSN_1835E8AD0:

		if ( == 0)
            goto INSN_1835E8B12
        endif
		System.Int32 12 = 12

		Unity.Mathematics.quaternion quaternion = ProjectM.Network.NetworkSync.ReadQuaternion2D()
		this.NetworkInterpolated_Shared_ServerRotation = constant206

		INSN_1835E8B12:

		if ( == 0)
            goto INSN_1835E8B3E
        endif

		System.Single single23 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity = single23

		System.Single single24 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity.y = single24

		INSN_1835E8B3E:

		System.Boolean boolean60 = netBuffer.ReadBoolean()
		this.NetworkInterpolated_Shared_Simulate = boolean60

		INSN_1835E8B4F:

		if ( == 0)
            goto INSN_1835E8B7B
        endif

		System.Boolean boolean61 = netBuffer.ReadBoolean()

		if (boolean61 == False)
            goto INSN_1835E8B7B
        endif
		ulong local328 = 0
		System.Int32 6 = 6

		System.Int32 int3214 = netBuffer.ReadRangedInteger(local328, 6) //(Int32 min, Int32 max)
		this.PlacementDestroyData_DestroyReason = int3214

		INSN_1835E8B7B:

		if ( == 0)
            goto INSN_1835E8C20
        endif

		System.Boolean boolean62 = netBuffer.ReadBoolean()
		boolean23 = boolean62

		System.Boolean boolean63 = netBuffer.ReadBoolean()
		boolean24 = boolean63

		System.Boolean boolean64 = netBuffer.ReadBoolean()
		boolean21 = boolean64

		if (boolean23 == False)
            goto INSN_1835E8BCC
        endif

		System.Boolean boolean65 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool8 = ProjectM.ModifiableBool.ForceSet(boolean65) //(Boolean value)
		this.Stealthable_IsStealthed = modifiableBool8

		INSN_1835E8BCC:

		if (boolean24 == False)
            goto INSN_1835E8BEC
        endif

		System.Boolean boolean66 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool9 = ProjectM.ModifiableBool.ForceSet(boolean66) //(Boolean value)
		this.Stealthable_ModelInvisible = modifiableBool9

		INSN_1835E8BEC:

		if (boolean21 == False)
            goto INSN_1835E8C20
        endif

		System.Int32 int3215 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3215.
		this.Stealthable_StealthBushId._Identifier = int3215

		INSN_1835E8C20:

		if ( == 0)
            goto INSN_1835E8DD0
        endif

		System.Boolean boolean67 = netBuffer.ReadBoolean()
		boolean23 = boolean67

		System.Boolean boolean68 = netBuffer.ReadBoolean()
		boolean24 = boolean68

		System.Boolean boolean69 = netBuffer.ReadBoolean()
		boolean21 = boolean69

		System.Boolean boolean70 = netBuffer.ReadBoolean()
		boolean22 = boolean70

		System.Boolean boolean71 = netBuffer.ReadBoolean()

		System.Boolean boolean72 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_1835E8CCE
        endif
		ulong local360 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float22 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local360) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_AimDirection = single24
		this.TargetDirection_AimDirection.z = local310

		INSN_1835E8CCE:

		if (boolean24 == False)
            goto INSN_1835E8CEE
        endif

		System.Boolean boolean73 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool10 = ProjectM.ModifiableBool.ForceSet(boolean73) //(Boolean value)
		this.TargetDirection_CanRotate = modifiableBool10

		INSN_1835E8CEE:

		if (boolean21 == False)
            goto INSN_1835E8D39
        endif
		ulong local366 = 0
		ulong local367 = 0

		System.Single single25 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local367, 5000, local366) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.TargetDirection_DefaultRotationSpeed = single25

		INSN_1835E8D39:

		if (boolean22 == False)
            goto INSN_1835E8D8E
        endif
		ulong local371 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float23 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local371) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_Direction = single25
		this.TargetDirection_Direction.z = local367

		INSN_1835E8D8E:

		if ( == 0)
            goto INSN_1835E8DAF
        endif

		System.Boolean boolean74 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool11 = ProjectM.ModifiableBool.ForceSet(boolean74) //(Boolean value)
		this.TargetDirection_ForceRotateTowardsMovement = modifiableBool11

		INSN_1835E8DAF:

		if ( == 0)
            goto INSN_1835E8DD0
        endif

		System.Boolean boolean75 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool12 = ProjectM.ModifiableBool.ForceSet(boolean75) //(Boolean value)
		this.TargetDirection_RotateTowardsMouse = modifiableBool12

		INSN_1835E8DD0:

		if ( == 0)
            goto INSN_1835E8E52
        endif

		System.Boolean boolean76 = netBuffer.ReadBoolean()

		if (boolean76 == False)
            goto INSN_1835E8E52
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId7

		System.Char char = System.Convert.ToChar({'229' (constant value of type System.UInt16)}) //(UInt16 value)

		.AddOrUpdateComponentWeakRef()

		INSN_1835E8E52:

		if ( == 0)
            goto INSN_1835E8E88
        endif

		System.Boolean boolean77 = netBuffer.ReadBoolean()

		if (boolean77 == False)
            goto INSN_1835E8E88
        endif
		ulong local392 = 0

		System.Int32 int3216 = netBuffer.ReadRangedInteger(local392, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int3216

		INSN_1835E8E88:

		if ( == 0)
            goto INSN_1835E8EB6
        endif

		System.Boolean boolean78 = netBuffer.ReadBoolean()

		if (boolean78 == False)
            goto INSN_1835E8EB6
        endif

		INSN_1835E8EB6:

		if ( == 0)
            goto INSN_1835E8F2A
        endif

		System.Boolean boolean79 = netBuffer.ReadBoolean()

		System.Boolean boolean80 = netBuffer.ReadBoolean()

		if (boolean79 == False)
            goto INSN_1835E8EF5
        endif

		System.Boolean boolean81 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool13 = ProjectM.ModifiableBool.ForceSet(boolean81) //(Boolean value)
		this.Vision_FlyingHeightVision = modifiableBool13

		INSN_1835E8EF5:

		if (boolean80 == False)
            goto INSN_1835E8F2A
        endif

		System.Single single26 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat13 = ProjectM.ModifiableFloat.ForceSet(single26) //(Single value)
		System.UInt16 _Identifier13 = modifiableFloat13._Identifier
		this.Vision_Range._Identifier = _Identifier13

		INSN_1835E8F2A:
		return


