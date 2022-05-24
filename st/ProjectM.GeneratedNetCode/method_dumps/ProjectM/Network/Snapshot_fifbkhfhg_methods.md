Type: Snapshot_fifbkhfhg


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_fifbkhfhg
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer>& buffer_AbilityGroupSlotBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 69 = 69
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local6 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local10, 17) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 16 = 16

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
		ulong local29 = 0

		if (item != 0)
		    System.Int32 17 = 17

		    [instruction error - managed method being called is null]
		    System.Int32 18 = 18

		    [instruction error - managed method being called is null]
		    System.Int32 19 = 19

		    [instruction error - managed method being called is null]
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
                goto INSN_18363CE27
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastAbility = this.AbilityBar_Shared_CastAbility

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastAbility) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_18363CE27:

		    if (item == 0)
                goto INSN_18363CE73
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastGroup = this.AbilityBar_Shared_CastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_18363CE73:

		    if (item == 0)
                goto INSN_18363CE88
            endif

		    netBuffer.Write()

		    INSN_18363CE88:

		    if ( == 0)
                goto INSN_18363D0C7
            endif
		    System.Single abilityBar_Shared_CastTime = this.AbilityBar_Shared_CastTime

		    if (local29 > abilityBar_Shared_CastTime)
                goto INSN_18363CEAF
            endif

		    if (abilityBar_Shared_CastTime <= 10)
                goto INSN_18363D057
            endif

		    INSN_18363CEAF:
		    System.Object[] local73 = new System.Object[4]

		    if (local73 == 0)
                goto INSN_18363CF03
            endif

		    if (local73 == 0)
                goto INSN_18363F097
            endif

		    INSN_18363CF03:
		    local73[0] = local73
		    System.Single abilityBar_Shared_CastTime2 = this.AbilityBar_Shared_CastTime

		    if (local73 == 0)
                goto INSN_18363CF58
            endif

		    if (local73 == 0)
                goto INSN_18363F0B7
            endif

		    INSN_18363CF58:
		    local73[1] = local73

		    if (local77 == 0)
                goto INSN_18363CFAA
            endif

		    if (local77 == 0)
                goto INSN_18363F0D7
            endif

		    INSN_18363CFAA:
		    local73[2] = local77

		    if (local77 == 0)
                goto INSN_18363CFFC
            endif

		    if (local77 == 0)
                goto INSN_18363F0F7
            endif

		    INSN_18363CFFC:
		    local73[3] = local77

		    System.String string = System.String.Format("Synced Float '(float)AbilityBar_Shared_CastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local73) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single abilityBar_Shared_CastTime3 = this.AbilityBar_Shared_CastTime

		    INSN_18363D057:
		    abilityBar_Shared_CastTime2 = abilityBar_Shared_CastTime3

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_18363D06B
            endif

		    if (abilityBar_Shared_CastTime3 <= 10)
                goto INSN_18363D06F
            endif

		    INSN_18363D06B:

		    INSN_18363D06F:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_18363D082
            endif

		    if (local29 <= 10)
                goto INSN_18363D085
            endif

		    INSN_18363D082:
		    ulong local85 = 0

		    INSN_18363D085:
		    ulong local86 = 0
		    ulong local87 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local85, local87, 10, local88) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_18363D0C7:
		    ulong local89 = 0

		    if ( == 0)
                goto INSN_18363D0E1
            endif
		    System.Single _Value = this.AbilityBar_Shared_CooldownModifier._Value

		    netBuffer.Write(_Value) //(Single source)

		    INSN_18363D0E1:

		    if ( == 0)
                goto INSN_18363D313
            endif
		    System.Single abilityBar_Shared_GlobalCooldown = this.AbilityBar_Shared_GlobalCooldown

		    if (local29 > abilityBar_Shared_GlobalCooldown)
                goto INSN_18363D100
            endif

		    if (abilityBar_Shared_GlobalCooldown <= 10)
                goto INSN_18363D2A8
            endif

		    INSN_18363D100:
		    System.Object[] local93 = new System.Object[4]

		    if (local93 == 0)
                goto INSN_18363D154
            endif

		    if (local93 == 0)
                goto INSN_18363F11D
            endif

		    INSN_18363D154:
		    local93[0] = local93
		    System.Single abilityBar_Shared_GlobalCooldown2 = this.AbilityBar_Shared_GlobalCooldown

		    if (local93 == 0)
                goto INSN_18363D1A9
            endif

		    if (local93 == 0)
                goto INSN_18363F13D
            endif

		    INSN_18363D1A9:
		    local93[1] = local93

		    if (local97 == 0)
                goto INSN_18363D1FB
            endif

		    if (local97 == 0)
                goto INSN_18363F15D
            endif

		    INSN_18363D1FB:
		    local93[2] = local97

		    if (local97 == 0)
                goto INSN_18363D24D
            endif

		    if (local97 == 0)
                goto INSN_18363F17D
            endif

		    INSN_18363D24D:
		    local93[3] = local97

		    System.String string2 = System.String.Format("Synced Float '(float)AbilityBar_Shared_GlobalCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local93) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single abilityBar_Shared_GlobalCooldown3 = this.AbilityBar_Shared_GlobalCooldown

		    INSN_18363D2A8:
		    abilityBar_Shared_GlobalCooldown2 = abilityBar_Shared_GlobalCooldown3

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_18363D2BC
            endif

		    if (abilityBar_Shared_GlobalCooldown3 <= 10)
                goto INSN_18363D2C0
            endif

		    INSN_18363D2BC:

		    INSN_18363D2C0:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_18363D2D3
            endif

		    if (local29 <= 10)
                goto INSN_18363D2D6
            endif

		    INSN_18363D2D3:
		    ulong local105 = 0

		    INSN_18363D2D6:
		    ulong local106 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local105, local106, 10, local107) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_18363D313:

		    if ( == 0)
                goto INSN_18363D328
            endif

		    netBuffer.Write()

		    INSN_18363D328:

		    if ( == 0)
                goto INSN_18363D33D
            endif
		    System.Int32 _Value2 = this.AbilityBar_Shared_LimitAbilityPriority._Value

		    netBuffer.Write(_Value2) //(Int32 source)

		    INSN_18363D33D:

		    if ( == 0)
                goto INSN_18363D56F
            endif
		    System.Single abilityBar_Shared_PostCastTime = this.AbilityBar_Shared_PostCastTime

		    if (local29 > abilityBar_Shared_PostCastTime)
                goto INSN_18363D35C
            endif

		    if (abilityBar_Shared_PostCastTime <= 10)
                goto INSN_18363D504
            endif

		    INSN_18363D35C:
		    System.Object[] local113 = new System.Object[4]

		    if (local113 == 0)
                goto INSN_18363D3B0
            endif

		    if (local113 == 0)
                goto INSN_18363F19D
            endif

		    INSN_18363D3B0:
		    local113[0] = local113
		    System.Single abilityBar_Shared_PostCastTime2 = this.AbilityBar_Shared_PostCastTime

		    if (local113 == 0)
                goto INSN_18363D405
            endif

		    if (local113 == 0)
                goto INSN_18363F1C3
            endif

		    INSN_18363D405:
		    local113[1] = local113

		    if (local117 == 0)
                goto INSN_18363D457
            endif

		    if (local117 == 0)
                goto INSN_18363F1E3
            endif

		    INSN_18363D457:
		    local113[2] = local117

		    if (local117 == 0)
                goto INSN_18363D4A9
            endif

		    if (local117 == 0)
                goto INSN_18363F203
            endif

		    INSN_18363D4A9:
		    local113[3] = local117

		    System.String string3 = System.String.Format("Synced Float '(float)AbilityBar_Shared_PostCastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local113) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single abilityBar_Shared_PostCastTime3 = this.AbilityBar_Shared_PostCastTime

		    INSN_18363D504:
		    abilityBar_Shared_PostCastTime2 = abilityBar_Shared_PostCastTime3

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_18363D518
            endif

		    if (abilityBar_Shared_PostCastTime3 <= 10)
                goto INSN_18363D51C
            endif

		    INSN_18363D518:

		    INSN_18363D51C:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_18363D52F
            endif

		    if (local29 <= 10)
                goto INSN_18363D532
            endif

		    INSN_18363D52F:
		    ulong local125 = 0

		    INSN_18363D532:
		    ulong local126 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local125, local126, 10, local127) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_18363D56F:

		    if ( == 0)
                goto INSN_18363D5BD
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_PreviousCastGroup = this.AbilityBar_Shared_PreviousCastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_PreviousCastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean3 = .TryAdd()

		    INSN_18363D5BD:

		    if ( == 0)
                goto INSN_18363D5D2
            endif
		    System.Int32 abilityBar_Shared_ServerCastCounter = this.AbilityBar_Shared_ServerCastCounter

		    netBuffer.Write(abilityBar_Shared_ServerCastCounter) //(Int32 source)

		    INSN_18363D5D2:

		    if ( == 0)
                goto INSN_18363D5E7
            endif
		    System.Int32 abilityBar_Shared_ServerInterruptCounter = this.AbilityBar_Shared_ServerInterruptCounter

		    netBuffer.Write(abilityBar_Shared_ServerInterruptCounter) //(Int32 source)

		    INSN_18363D5E7:

		    if ( == 0)
                goto INSN_18363D5FE
            endif
		    System.Single _Value3 = this.AbilityBar_Shared_SpellCooldownModifier._Value

		    netBuffer.Write(_Value3) //(Single source)

		    INSN_18363D5FE:

		    if ( == 0)
                goto INSN_18363D614
            endif
		    System.Single _Value4 = this.AbilityBar_Shared_TravelCooldownModifier._Value

		    netBuffer.Write(_Value4) //(Single source)

		    INSN_18363D614:

		    if ( == 0)
                goto INSN_18363D62A
            endif
		    System.Single _Value5 = this.AbilityBar_Shared_WeaponCooldownModifier._Value

		    netBuffer.Write(_Value5) //(Single source)

		    INSN_18363D62A:
		endif
        

		if ( == 0)
            goto INSN_18363D737
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_18363D737
        endif

		T item2 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean4 = .TryAdd()

		netBuffer.Write()
		local6 += 1

		System.Int32 length3 = netBuffer.Length

		INSN_18363D737:

		if (item == 0)
            goto INSN_18363DF3A
        endif
		System.Int32 35 = 35

		[instruction error - managed method being called is null]
		System.Int32 36 = 36

		[instruction error - managed method being called is null]

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)
		System.Boolean aiMove_Shared_HasNextWaypoint = this.AiMove_Shared_HasNextWaypoint

		netBuffer.Write(aiMove_Shared_HasNextWaypoint) //(Boolean value)
		System.Boolean aiMove_Shared_HasWaypoint = this.AiMove_Shared_HasWaypoint

		netBuffer.Write(aiMove_Shared_HasWaypoint) //(Boolean value)

		if (length3 == 0)
            goto INSN_18363DB6C
        endif
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint <= 0x3200)
            goto INSN_18363D96D
        endif
		System.Object[] local159 = new System.Object[4]

		if (local159 == 0)
            goto INSN_18363D816
        endif

		if (local159 == 0)
            goto INSN_18363F223
        endif

		INSN_18363D816:
		local159[0] = local159
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint2 = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_18363D867
        endif

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_18363F249
        endif

		INSN_18363D867:
		local159[1] = aiMove_Shared_NextWaypoint2
		ulong local162 = 0

		if (local163 == 0)
            goto INSN_18363D8B9
        endif

		if (local163 == 0)
            goto INSN_18363F269
        endif

		INSN_18363D8B9:
		local159[2] = local163

		if (local165 == 0)
            goto INSN_18363D90C
        endif

		if (local165 == 0)
            goto INSN_18363F289
        endif

		INSN_18363D90C:
		local159[3] = local165

		System.String string4 = System.String.Format("Synced Integer '(int)AiMove_Shared_NextWaypoint.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local159) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint3 = this.AiMove_Shared_NextWaypoint

		INSN_18363D96D:
		ulong local170 = 0
		ulong local171 = 0

		System.Int32 int32 = netBuffer.WriteRangedInteger(local171, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)
		System.Int32 int322 = this.AiMove_Shared_NextWaypoint.y

		if (int322 <= 0x3200)
            goto INSN_18363DB4B
        endif
		System.Object[] local174 = new System.Object[4]

		if (local174 == 0)
            goto INSN_18363D9F6
        endif

		if (local174 == 0)
            goto INSN_18363F2A9
        endif

		INSN_18363D9F6:
		local174[0] = local174
		System.Int32 int323 = this.AiMove_Shared_NextWaypoint.y

		if (int323 == 0)
            goto INSN_18363DA47
        endif

		if (int323 == 0)
            goto INSN_18363F2C9
        endif

		INSN_18363DA47:
		local174[1] = int323

		if (local177 == 0)
            goto INSN_18363DA96
        endif

		if (local177 == 0)
            goto INSN_18363F2E9
        endif

		INSN_18363DA96:
		local174[2] = local177

		if (local179 == 0)
            goto INSN_18363DAE9
        endif

		if (local179 == 0)
            goto INSN_18363F309
        endif

		INSN_18363DAE9:
		local174[3] = local179

		System.String string5 = System.String.Format("Synced Integer '(int)AiMove_Shared_NextWaypoint.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local174) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string5) //(Object message)
		System.Int32 int324 = this.AiMove_Shared_NextWaypoint.y

		INSN_18363DB4B:
		ulong local184 = 0

		System.Int32 int325 = netBuffer.WriteRangedInteger(local184, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)

		INSN_18363DB6C:

		if (length3 == 0)
            goto INSN_18363DF3A
        endif
		Unity.Mathematics.int2 aiMove_Shared_Waypoint = this.AiMove_Shared_Waypoint

		if (aiMove_Shared_Waypoint <= 0x3200)
            goto INSN_18363DD3A
        endif
		System.Object[] local188 = new System.Object[4]



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_fifbkhfhg
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer> buffer_AbilityGroupSlotBuffer)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 17 = 17
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.NetworkSync.ReadBitsUpTo64()

		[instruction error - managed method being called is null]
		System.Int32 16 = 16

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
                goto INSN_18363BBDF
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastAbility = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_18363BBDF:

		    if (boolean3 == False)
                goto INSN_18363BC40
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastGroup = networkId2

		    [instruction error - managed method being called is null]
		    ulong local70 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_18363BC40:
		    ulong local71 = 0

		    if (boolean4 == False)
                goto INSN_18363BC58
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_18363BC58:

		    if ( == 0)
                goto INSN_18363BCA3
            endif
		    ulong local74 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local74, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_CastTime = single

		    INSN_18363BCA3:

		    if ( == 0)
                goto INSN_18363BCD3
            endif

		    System.Single single2 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single2) //(Single value)
		    System.UInt16 _Identifier = modifiableFloat._Identifier
		    this.AbilityBar_Shared_CooldownModifier._Identifier = _Identifier

		    INSN_18363BCD3:

		    if ( == 0)
                goto INSN_18363BD16
            endif
		    ulong local81 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local81, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_GlobalCooldown = single3

		    INSN_18363BD16:

		    if ( == 0)
                goto INSN_18363BD2A
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_InterruptTypes = int32

		    INSN_18363BD2A:

		    if ( == 0)
                goto INSN_18363BD59
            endif

		    System.Int32 int322 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]
		      = int322.
		    this.AbilityBar_Shared_LimitAbilityPriority._Identifier = int322

		    INSN_18363BD59:

		    if ( == 0)
                goto INSN_18363BD9C
            endif
		    ulong local88 = 0

		    System.Single single4 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local88, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_PostCastTime = single4

		    INSN_18363BD9C:

		    if ( == 0)
                goto INSN_18363BDF9
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_PreviousCastGroup = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_18363BDF9:

		    if ( == 0)
                goto INSN_18363BE0D
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerCastCounter = int323

		    INSN_18363BE0D:

		    if ( == 0)
                goto INSN_18363BE21
            endif

		    System.Int32 int324 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerInterruptCounter = int324

		    INSN_18363BE21:

		    if ( == 0)
                goto INSN_18363BE51
            endif

		    System.Single single5 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.ModifiableFloat.ForceSet(single5) //(Single value)
		    System.UInt16 _Identifier2 = modifiableFloat2._Identifier
		    this.AbilityBar_Shared_SpellCooldownModifier._Identifier = _Identifier2

		    INSN_18363BE51:

		    if ( == 0)
                goto INSN_18363BE81
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    single5 = single6

		    ProjectM.ModifiableFloat modifiableFloat3 = ProjectM.ModifiableFloat.ForceSet(single6) //(Single value)
		    System.UInt16 _Identifier3 = modifiableFloat3._Identifier
		    this.AbilityBar_Shared_TravelCooldownModifier._Identifier = _Identifier3

		    INSN_18363BE81:

		    if ( == 0)
                goto INSN_18363BEB1
            endif

		    System.Single single7 = netBuffer.ReadFloat()
		    single5 = single7

		    ProjectM.ModifiableFloat modifiableFloat4 = ProjectM.ModifiableFloat.ForceSet(single7) //(Single value)
		    System.UInt16 _Identifier4 = modifiableFloat4._Identifier
		    this.AbilityBar_Shared_WeaponCooldownModifier._Identifier = _Identifier4

		    INSN_18363BEB1:
		endif
        

		if ( == 0)
            goto INSN_18363BFB4
        endif

		System.Int32 int325 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_AbilityGroupSlotBuffer.Clear()

		if (int325 <= 0)
            goto INSN_18363BFB4
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		ulong local122 = 0

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		System.Int32 int326 = networkId4.Add(local122) //(T elem)
		local5 += 1

		INSN_18363BFB4:

		if ( == 0)
            goto INSN_18363C05F
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		System.Boolean boolean21 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasNextWaypoint = boolean21

		System.Boolean boolean22 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasWaypoint = boolean22

		if (boolean19 == False)
            goto INSN_18363C026
        endif
		ulong local134 = 0

		System.Int32 int327 = netBuffer.ReadRangedInteger(local134, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint = int327
		ulong local137 = 0

		System.Int32 int328 = netBuffer.ReadRangedInteger(local137, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint.y = int328

		INSN_18363C026:

		if (boolean20 == False)
            goto INSN_18363C05F
        endif
		ulong local140 = 0

		System.Int32 int329 = netBuffer.ReadRangedInteger(local140, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint = int329
		ulong local143 = 0

		System.Int32 int3210 = netBuffer.ReadRangedInteger(local143, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint.y = int3210

		INSN_18363C05F:

		if ( == 0)
            goto INSN_18363C0A2
        endif

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_18363C0A2
        endif

		System.Int32 int3211 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3211.
		this.FactionReference_FactionGuid._Identifier = int3211

		INSN_18363C0A2:

		if ( == 0)
            goto INSN_18363C1D9
        endif

		System.Boolean boolean24 = netBuffer.ReadBoolean()
		boolean19 = boolean24

		System.Boolean boolean25 = netBuffer.ReadBoolean()
		boolean20 = boolean25

		System.Boolean boolean26 = netBuffer.ReadBoolean()

		System.Boolean boolean27 = netBuffer.ReadBoolean()

		System.Boolean boolean28 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean28

		if (boolean19 == False)
            goto INSN_18363C127
        endif

		System.Single single8 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat5 = ProjectM.ModifiableFloat.ForceSet(single8) //(Single value)
		System.UInt16 _Identifier5 = modifiableFloat5._Identifier
		this.Health_MaxHealth._Identifier = _Identifier5

		INSN_18363C127:

		if (boolean20 == False)
            goto INSN_18363C178
        endif
		ulong local166 = 0

		System.Single single9 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local166, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single9

		INSN_18363C178:

		if (boolean26 == False)
            goto INSN_18363C190
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_18363C190:

		if (boolean27 == False)
            goto INSN_18363C1D9
        endif
		ulong local171 = 0

		System.Single single10 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local171, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single10

		INSN_18363C1D9:

		if ( == 0)
            goto INSN_18363C210
        endif

		System.Boolean boolean29 = netBuffer.ReadBoolean()

		if (boolean29 == False)
            goto INSN_18363C210
        endif

		System.Boolean boolean30 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool2 = ProjectM.ModifiableBool.ForceSet(boolean30) //(Boolean value)
		this.Height_DisableCorrection = modifiableBool2

		INSN_18363C210:

		if ( == 0)
            goto INSN_18363C235
        endif

		System.Boolean boolean31 = netBuffer.ReadBoolean()

		if (boolean31 == False)
            goto INSN_18363C235
        endif

		System.Byte byte = netBuffer.ReadByte()
		this.HybridModelSeed_Seed = byte

		INSN_18363C235:

		if ( == 0)
            goto INSN_18363C24C
        endif

		System.Boolean boolean32 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean32

		INSN_18363C24C:

		if ( == 0)
            goto INSN_18363C27B
        endif

		System.Boolean boolean33 = netBuffer.ReadBoolean()

		if (boolean33 == False)
            goto INSN_18363C27B
        endif

		System.Boolean boolean34 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool3 = ProjectM.ModifiableBool.ForceSet(boolean34) //(Boolean value)
		this.IsSpellControlled_Value = modifiableBool3

		INSN_18363C27B:

		if ( == 0)
            goto INSN_18363C2DA
        endif

		System.Boolean boolean35 = netBuffer.ReadBoolean()
		boolean19 = boolean35

		System.Boolean boolean36 = netBuffer.ReadBoolean()
		boolean20 = boolean36

		if (boolean19 == False)
            goto INSN_18363C2BA
        endif

		System.Boolean boolean37 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool4 = ProjectM.ModifiableBool.ForceSet(boolean37) //(Boolean value)
		this.MapCollision_FlyOnly = modifiableBool4

		INSN_18363C2BA:

		if (boolean20 == False)
            goto INSN_18363C2DA
        endif

		System.Boolean boolean38 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool5 = ProjectM.ModifiableBool.ForceSet(boolean38) //(Boolean value)
		this.MapCollision_IsActive = modifiableBool5

		INSN_18363C2DA:

		if ( == 0)
            goto INSN_18363C34E
        endif

		System.Boolean boolean39 = netBuffer.ReadBoolean()
		boolean19 = boolean39

		System.Boolean boolean40 = netBuffer.ReadBoolean()
		boolean20 = boolean40

		if (boolean19 == False)
            goto INSN_18363C319
        endif

		System.Boolean boolean41 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool6 = ProjectM.ModifiableBool.ForceSet(boolean41) //(Boolean value)
		this.Movement_CanMove = modifiableBool6

		INSN_18363C319:

		if (boolean20 == False)
            goto INSN_18363C34E
        endif

		System.Single single11 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat6 = ProjectM.ModifiableFloat.ForceSet(single11) //(Single value)
		System.UInt16 _Identifier6 = modifiableFloat6._Identifier
		this.Movement_Speed._Identifier = _Identifier6

		INSN_18363C34E:

		if ( == 0)
            goto INSN_18363C50C
        endif

		System.Boolean boolean42 = netBuffer.ReadBoolean()
		boolean19 = boolean42

		System.Boolean boolean43 = netBuffer.ReadBoolean()
		boolean20 = boolean43

		System.Boolean boolean44 = netBuffer.ReadBoolean()
		boolean26 = boolean44

		System.Boolean boolean45 = netBuffer.ReadBoolean()
		boolean27 = boolean45

		System.Boolean boolean46 = netBuffer.ReadBoolean()

		System.Boolean boolean47 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_18363C3BF
        endif

		System.Double double3 = netBuffer.ReadDouble()

		INSN_18363C3BF:

		if (boolean20 == False)
            goto INSN_18363C414
        endif
		System.Int32 12 = 12

		Unity.Mathematics.float2 float2 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, True) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.NetworkInterpolated_Shared_Movement = double3
		this.NetworkInterpolated_Shared_Movement.y = single11

		INSN_18363C414:

		if (boolean26 == False)
            goto INSN_18363C462
        endif
		ulong local232 = 0

		System.Single single12 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local232, 15, 3) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.NetworkInterpolated_Shared_ServerMoveVelocity = single12

		INSN_18363C462:

		if (boolean27 == False)
            goto INSN_18363C48D
        endif

		System.Single single13 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition = single13

		System.Single single14 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition.y = single14

		INSN_18363C48D:

		if ( == 0)
            goto INSN_18363C4CF
        endif
		System.Int32 12 = 12

		Unity.Mathematics.quaternion quaternion = ProjectM.Network.NetworkSync.ReadQuaternion2D()
		this.NetworkInterpolated_Shared_ServerRotation = constant167

		INSN_18363C4CF:

		if ( == 0)
            goto INSN_18363C4FB
        endif

		System.Single single15 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity = single15

		System.Single single16 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity.y = single16

		INSN_18363C4FB:

		System.Boolean boolean48 = netBuffer.ReadBoolean()
		this.NetworkInterpolated_Shared_Simulate = boolean48

		INSN_18363C50C:

		if ( == 0)
            goto INSN_18363C538
        endif

		System.Boolean boolean49 = netBuffer.ReadBoolean()

		if (boolean49 == False)
            goto INSN_18363C538
        endif
		ulong local250 = 0
		System.Int32 6 = 6

		System.Int32 int3212 = netBuffer.ReadRangedInteger(local250, 6) //(Int32 min, Int32 max)
		this.PlacementDestroyData_DestroyReason = int3212

		INSN_18363C538:

		if ( == 0)
            goto INSN_18363C6E8
        endif

		System.Boolean boolean50 = netBuffer.ReadBoolean()
		boolean19 = boolean50

		System.Boolean boolean51 = netBuffer.ReadBoolean()
		boolean20 = boolean51

		System.Boolean boolean52 = netBuffer.ReadBoolean()
		boolean26 = boolean52

		System.Boolean boolean53 = netBuffer.ReadBoolean()
		boolean27 = boolean53

		System.Boolean boolean54 = netBuffer.ReadBoolean()

		System.Boolean boolean55 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_18363C5E6
        endif
		ulong local265 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float22 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local265) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_AimDirection = single16
		this.TargetDirection_AimDirection.z = local232

		INSN_18363C5E6:

		if (boolean20 == False)
            goto INSN_18363C606
        endif

		System.Boolean boolean56 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool7 = ProjectM.ModifiableBool.ForceSet(boolean56) //(Boolean value)
		this.TargetDirection_CanRotate = modifiableBool7

		INSN_18363C606:

		if (boolean26 == False)
            goto INSN_18363C651
        endif
		ulong local271 = 0
		ulong local272 = 0

		System.Single single17 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local272, 5000, local271) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.TargetDirection_DefaultRotationSpeed = single17

		INSN_18363C651:

		if (boolean27 == False)
            goto INSN_18363C6A6
        endif
		ulong local276 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float23 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local276) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_Direction = single17
		this.TargetDirection_Direction.z = local272

		INSN_18363C6A6:

		if ( == 0)
            goto INSN_18363C6C7
        endif

		System.Boolean boolean57 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool8 = ProjectM.ModifiableBool.ForceSet(boolean57) //(Boolean value)
		this.TargetDirection_ForceRotateTowardsMovement = modifiableBool8

		INSN_18363C6C7:

		if ( == 0)
            goto INSN_18363C6E8
        endif

		System.Boolean boolean58 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool9 = ProjectM.ModifiableBool.ForceSet(boolean58) //(Boolean value)
		this.TargetDirection_RotateTowardsMouse = modifiableBool9

		INSN_18363C6E8:

		if ( == 0)
            goto INSN_18363C76A
        endif

		System.Boolean boolean59 = netBuffer.ReadBoolean()

		if (boolean59 == False)
            goto INSN_18363C76A
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId5

		System.Char char = System.Convert.ToChar({'642' (constant value of type System.UInt16)}) //(UInt16 value)

		.AddOrUpdateComponentWeakRef()

		INSN_18363C76A:

		if ( == 0)
            goto INSN_18363C7A0
        endif

		System.Boolean boolean60 = netBuffer.ReadBoolean()

		if (boolean60 == False)
            goto INSN_18363C7A0
        endif
		ulong local297 = 0

		System.Int32 int3213 = netBuffer.ReadRangedInteger(local297, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int3213

		INSN_18363C7A0:

		if ( == 0)
            goto INSN_18363C814
        endif

		System.Boolean boolean61 = netBuffer.ReadBoolean()

		System.Boolean boolean62 = netBuffer.ReadBoolean()

		if (boolean61 == False)
            goto INSN_18363C7DF
        endif

		System.Boolean boolean63 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool10 = ProjectM.ModifiableBool.ForceSet(boolean63) //(Boolean value)
		this.Vision_FlyingHeightVision = modifiableBool10

		INSN_18363C7DF:

		if (boolean62 == False)
            goto INSN_18363C814
        endif

		System.Single single18 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat7 = ProjectM.ModifiableFloat.ForceSet(single18) //(Single value)
		System.UInt16 _Identifier7 = modifiableFloat7._Identifier
		this.Vision_Range._Identifier = _Identifier7

		INSN_18363C814:
		return


