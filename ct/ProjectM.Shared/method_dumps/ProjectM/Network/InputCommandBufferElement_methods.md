Type: InputCommandBufferElement


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.InputCommandBufferElement
	System.Double get_StartTime()
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.InputCommandBufferElement
	static System.Void SerializeReplay(Stunlock.Network.NetBufferOut& netBufferOut, ProjectM.Network.InputCommandBufferElement& command)

		ProjectM.Network.InputCommandBufferElement.Serialize(netBufferOut, command) //(NetBufferOut& netBuffer, InputCommandBufferElement& command)

		netBufferOut.Write()
		System.Single single = command.RawInput.AimPosition.y

		netBufferOut.Write(single) //(Single source)
		System.Single single2 = command.RawInput.AimPosition.z

		netBufferOut.Write(single2) //(Single source)

		netBufferOut.Write()
		System.Single single3 = command.RawInput.ProjectileAimPosition.y

		netBufferOut.Write(single3) //(Single source)
		System.Single single4 = command.RawInput.ProjectileAimPosition.z

		netBufferOut.Write(single4) //(Single source)

		netBufferOut.Write()
		System.Single single5 = command.RawInput.AimPositionPlane.y

		netBufferOut.Write(single5) //(Single source)
		System.Single single6 = command.RawInput.AimPositionPlane.z

		netBufferOut.Write(single6) //(Single source)
		System.Single single7 = command.RawInput.AimDirection.z
		System.Int32 12 = 12

		ProjectM.Network.NetworkSync.WriteDirection2D()
		System.Single aimLength = command.RawInput.AimLength
		single7 = aimLength

		[instruction error - managed method being called is null]

		if (single7 == 0)

		    if (aimLength > 90)
		    endif
            
		endif
        
		single7 = aimLength

		[instruction error - managed method being called is null]
		ulong local27 = 0

		if (single7 != 0)
            goto INSN_1833CC639
        endif

		if (local27 <= aimLength)
            goto INSN_1833CC63C
        endif

		INSN_1833CC639:
		ulong local28 = 0

		INSN_1833CC63C:

		netBufferOut.WriteRangedSingle(local28, local27, 90, local30) //(Single value, Single min, Single max, Int32 numberOfBits)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.InputCommandBufferElement
	static System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer, ProjectM.Network.InputCommandBufferElement& command)
		System.Single deltaTime = command.DeltaTime
		ulong local3 = 0

		netBuffer.Write(deltaTime) //(Single source)
		System.Int32 serverFrame = command.ServerFrame

		netBuffer.Write(serverFrame) //(Int32 source)
		System.Int32 clientFrame = command.ClientFrame

		netBuffer.Write(clientFrame) //(Int32 source)

		netBuffer.Write(deltaTime) //(Double source)
		System.Boolean canRotate = command.RotationInput.CanRotate

		netBuffer.Write(canRotate) //(Boolean value)
		ulong local12 = 0
		System.Single single = command.RotationInput.ForcedDirection.z

		if (1 == 0)

		    if (1 != 0)
		    endif
            
		endif
        

		netBuffer.Write(True) //(Boolean value)

		netBuffer.WritePadBits()

		System.Single single2 = Unity.Mathematics.math.length()

		ProjectM.Network.NetworkSync.WriteDirection2D()

		[instruction error - managed method being called is null]

		if (1 != 0)
            goto INSN_1833CC7EC
        endif

		if (single2 <= 1)
            goto INSN_1833CC7F0
        endif

		INSN_1833CC7EC:

		INSN_1833CC7F0:

		[instruction error - managed method being called is null]

		if (1 != 0)
            goto INSN_1833CC805
        endif

		if (local12 <= 1)
            goto INSN_1833CC809
        endif

		INSN_1833CC805:
		ulong local23 = 0

		INSN_1833CC809:
		ulong local24 = 0

		netBuffer.WriteRangedSingle(local23, local24, 1, local25) //(Single value, Single min, Single max, Int32 numberOfBits)
		  = command.

		[instruction error - managed method being called is null]

		if (1 != 0)
            goto INSN_1833CC843
        endif

		if (local23 <= 1)
            goto INSN_1833CC847
        endif

		INSN_1833CC843:

		INSN_1833CC847:

		[instruction error - managed method being called is null]

		if (1 != 0)
            goto INSN_1833CC85C
        endif

		if (local12 <= 1)
            goto INSN_1833CC860
        endif

		INSN_1833CC85C:
		ulong local28 = 0

		INSN_1833CC860:
		ulong local29 = 0

		netBuffer.WriteRangedSingle(local28, local29, 1, local30) //(Single value, Single min, Single max, Int32 numberOfBits)
		System.Single rotationSpeed = command.RotationInput.RotationSpeed

		netBuffer.Write(rotationSpeed) //(Single source)
		  = command.
		ulong local33 = 0
		System.Int32 12 = 12

		ProjectM.Network.NetworkSync.WriteDirection2D(netBuffer, local3, 12, local33) //(NetBufferOut& netBuffer, float2& direction, Int32 numOfBits, Boolean canBeZero)

		if (True == 0)
            goto INSN_1833CC925
        endif
		System.Single single3 = command.RotationInput.ForcedDirection.z
		ulong local36 = 0
		System.Int32 12 = 12

		ProjectM.Network.NetworkSync.WriteDirection2D(netBuffer, local3, 12, local36) //(NetBufferOut& netBuffer, float2& direction, Int32 numOfBits, Boolean canBeZero)

		INSN_1833CC925:
		  = command.

		System.Single single4 = Unity.Mathematics.math.length()

		ProjectM.Network.NetworkSync.WriteDirection2D()

		[instruction error - managed method being called is null]

		if (single3 != 0)
            goto INSN_1833CC98E
        endif

		if (single4 <= 1)
            goto INSN_1833CC992
        endif

		INSN_1833CC98E:

		INSN_1833CC992:

		[instruction error - managed method being called is null]

		if (single3 != 0)
            goto INSN_1833CC9A7
        endif

		if (local12 <= 1)
            goto INSN_1833CC9AB
        endif

		INSN_1833CC9A7:
		ulong local42 = 0

		INSN_1833CC9AB:
		ulong local43 = 0

		netBuffer.WriteRangedSingle(local42, local43, 1, local44) //(Single value, Single min, Single max, Int32 numberOfBits)

		netBuffer.Write()
		ProjectM.Network.NetworkId hoveredEntityNetworkId = command.RawInput.HoveredEntityNetworkId

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, hoveredEntityNetworkId) //(NetBufferOut& netBuffer, NetworkId networkId)
		System.Int32 1 = 1

		System.Int32 int32 = ProjectM.AnalogInputExtensions.ToIndex(1) //(AnalogInput analogInput)

		netBuffer.Write(local42) //(Single source)
		System.Int32 2 = 2

		System.Int32 int322 = ProjectM.AnalogInputExtensions.ToIndex(2) //(AnalogInput analogInput)

		netBuffer.Write(local42) //(Single source)
		System.Single timeSinceCast = command.TimeSinceCast

		netBuffer.Write(timeSinceCast) //(Single source)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.InputCommandBufferElement
	static System.Void SerializeAim(Stunlock.Network.NetBufferOut& netBuffer, ProjectM.Network.InputCommandBufferElement& lastCommand)

		netBuffer.Write()
		System.Single single = lastCommand.RawInput.AimPosition.y

		netBuffer.Write(single) //(Single source)
		System.Single single2 = lastCommand.RawInput.AimPosition.z

		netBuffer.Write(single2) //(Single source)

		netBuffer.Write()
		System.Single single3 = lastCommand.RawInput.ProjectileAimPosition.y

		netBuffer.Write(single3) //(Single source)
		System.Single single4 = lastCommand.RawInput.ProjectileAimPosition.z

		netBuffer.Write(single4) //(Single source)

		netBuffer.Write()
		System.Single single5 = lastCommand.RawInput.AimPositionPlane.y

		netBuffer.Write(single5) //(Single source)
		System.Single single6 = lastCommand.RawInput.AimPositionPlane.z

		netBuffer.Write(single6) //(Single source)
		System.Single single7 = lastCommand.RawInput.AimDirection.z
		System.Int32 12 = 12

		ProjectM.Network.NetworkSync.WriteDirection2D()
		System.Single aimLength = lastCommand.RawInput.AimLength
		single7 = aimLength

		[instruction error - managed method being called is null]

		if (single7 == 0)

		    if (aimLength > 90)
		    endif
            
		endif
        
		single7 = aimLength

		[instruction error - managed method being called is null]
		ulong local26 = 0

		if (single7 != 0)
            goto INSN_1833CC4A1
        endif

		if (local26 <= aimLength)
            goto INSN_1833CC4A4
        endif

		INSN_1833CC4A1:
		ulong local27 = 0

		INSN_1833CC4A4:

		netBuffer.WriteRangedSingle(local27, local26, 90, local29) //(Single value, Single min, Single max, Int32 numberOfBits)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.InputCommandBufferElement
	static System.Void DeserializeReplay(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.InputCommandBufferElement& command)

		ProjectM.Network.InputCommandBufferElement.Deserialize(netBuffer, command) //(NetBufferIn& netBuffer, InputCommandBufferElement& command)

		System.Single single = netBuffer.ReadFloat()
		command.RawInput.AimPosition = single

		System.Single single2 = netBuffer.ReadFloat()
		command.RawInput.AimPosition.y = single2

		System.Single single3 = netBuffer.ReadFloat()
		command.RawInput.AimPosition.z = single3

		System.Single single4 = netBuffer.ReadFloat()
		command.RawInput.ProjectileAimPosition = single4

		System.Single single5 = netBuffer.ReadFloat()
		command.RawInput.ProjectileAimPosition.y = single5

		System.Single single6 = netBuffer.ReadFloat()
		command.RawInput.ProjectileAimPosition.z = single6

		System.Single single7 = netBuffer.ReadFloat()
		command.RawInput.AimPositionPlane = single7

		System.Single single8 = netBuffer.ReadFloat()
		command.RawInput.AimPositionPlane.y = single8

		System.Single single9 = netBuffer.ReadFloat()
		command.RawInput.AimPositionPlane.z = single9
		ulong local22 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float2 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local22) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)

		Unity.Mathematics.float3 float3 = Float2Extensions.Float3FromXz()
		ulong local27 = 0
		System.Single single10 = float3.z
		command.RawInput.AimDirection.z = single10

		System.Single single11 = netBuffer.ReadRangedSingle(local27, 90, 10) //(Single min, Single max, Int32 numberOfBits)
		command.RawInput.AimLength = single11
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.InputCommandBufferElement
	static System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.InputCommandBufferElement& command)

		System.Single single = netBuffer.ReadFloat()
		command.DeltaTime = single

		System.Int32 int32 = netBuffer.ReadInt32()
		command.ServerFrame = int32

		System.Int32 int322 = netBuffer.ReadInt32()
		command.ClientFrame = int322
		command.OriginalClientFrame = int322

		System.Double double = netBuffer.ReadDouble()

		System.Boolean boolean = netBuffer.ReadBoolean()
		command.RotationInput.CanRotate = boolean

		System.Boolean boolean2 = netBuffer.ReadBoolean()

		netBuffer.ReadPadBits()
		System.Int32 12 = 12

		Unity.Mathematics.float2 float2 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, True) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		command. = 0
		ulong local17 = 0
		command.MovementInput = float2

		System.Single single2 = netBuffer.ReadRangedSingle(local17, 1, 12) //(Single min, Single max, Int32 numberOfBits)
		  = command.
		command.MovementInput = constant14
		ulong local21 = 0
		command. = 1

		System.Single single3 = netBuffer.ReadRangedSingle(local21, 1, 12) //(Single min, Single max, Int32 numberOfBits)
		command. = single3
		command.RotationInput.AimDependsOnRotation = False

		System.Single single4 = netBuffer.ReadFloat()
		command.RotationInput.RotationSpeed = single4
		ulong local26 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float22 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local26) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)

		Unity.Mathematics.float3 float3 = Float2Extensions.Float3FromXz()
		System.Single single5 = float3.z
		command. = single5
		ulong local32 = 0
		command.RotationInput.ForcedDirection = local32
		command.RotationInput.ForcedDirection.z = local32

		if (boolean2 != False)
		    ulong local34 = 0
		    System.Int32 12 = 12

		    Unity.Mathematics.float2 float23 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local34) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)

		    Unity.Mathematics.float3 float32 = Float2Extensions.Float3FromXz()
		    System.Single single6 = float32.z
		    command.RotationInput.ForcedDirection.z = single6
		endif
        
		System.Int32 12 = 12

		Unity.Mathematics.float2 float24 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, True) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		ulong local43 = 0
		command.RawInput = float24
		command. = 0

		System.Single single7 = netBuffer.ReadRangedSingle(local43, 1, 12) //(Single min, Single max, Int32 numberOfBits)
		ProjectM.EntityInput rawInput = command.RawInput
		  = command.
		command.RawInput = rawInput
		command. = local43

		System.UInt64 uInt64 = netBuffer.ReadUInt64()
		command.RawInput.State.InputsPressed = uInt64

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		command.RawInput.HoveredEntityNetworkId = networkId

		System.Single single8 = netBuffer.ReadFloat()
		System.Int32 1 = 1

		System.Int32 int323 = ProjectM.AnalogInputExtensions.ToIndex(1) //(AnalogInput analogInput)
		command.RawInput.State.AnalogValues = single8

		System.Single single9 = netBuffer.ReadFloat()
		single8 = single9
		System.Int32 2 = 2

		System.Int32 int324 = ProjectM.AnalogInputExtensions.ToIndex(2) //(AnalogInput analogInput)
		command.RawInput.State.AnalogValues = single8

		System.Single single10 = netBuffer.ReadFloat()
		command.TimeSinceCast = single10
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.InputCommandBufferElement
	static System.Void DeserializeAim(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.InputCommandBufferElement& command)

		System.Single single = netBuffer.ReadFloat()
		command.RawInput.AimPosition = single

		System.Single single2 = netBuffer.ReadFloat()
		command.RawInput.AimPosition.y = single2

		System.Single single3 = netBuffer.ReadFloat()
		command.RawInput.AimPosition.z = single3

		System.Single single4 = netBuffer.ReadFloat()
		command.RawInput.ProjectileAimPosition = single4

		System.Single single5 = netBuffer.ReadFloat()
		command.RawInput.ProjectileAimPosition.y = single5

		System.Single single6 = netBuffer.ReadFloat()
		command.RawInput.ProjectileAimPosition.z = single6

		System.Single single7 = netBuffer.ReadFloat()
		command.RawInput.AimPositionPlane = single7

		System.Single single8 = netBuffer.ReadFloat()
		command.RawInput.AimPositionPlane.y = single8

		System.Single single9 = netBuffer.ReadFloat()
		command.RawInput.AimPositionPlane.z = single9
		ulong local21 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float2 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local21) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)

		Unity.Mathematics.float3 float3 = Float2Extensions.Float3FromXz()
		ulong local26 = 0
		System.Single single10 = float3.z
		command.RawInput.AimDirection.z = single10

		System.Single single11 = netBuffer.ReadRangedSingle(local26, 90, 10) //(Single min, Single max, Int32 numberOfBits)
		command.RawInput.AimLength = single11
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.InputCommandBufferElement
	System.String ToString()
		System.Object[] local1 = new System.Object[5]

		if (local1 != 0)

		    if (local1 == 0)
                goto INSN_1833CCCC3
            endif
		endif
        
		local1[0] = local1

		if (local1 == 0)
            goto INSN_1833CCB8A
        endif

		if (local1 == 0)
            goto INSN_1833CCCE3
        endif

		INSN_1833CCB8A:
		local1[1] = local1
		System.Single deltaTime = this.DeltaTime

		if (local1 == 0)
            goto INSN_1833CCBE2
        endif

		if (local1 == 0)
            goto INSN_1833CCD03
        endif

		INSN_1833CCBE2:
		local1[2] = local1
		System.Int32 clientFrame = this.ClientFrame

		if (clientFrame == 0)
            goto INSN_1833CCC36
        endif

		if (clientFrame == 0)
            goto INSN_1833CCD23
        endif

		INSN_1833CCC36:
		local1[3] = clientFrame
		System.Int32 serverFrame = this.ServerFrame

		if (serverFrame == 0)
            goto INSN_1833CCC8A
        endif

		if (serverFrame == 0)
            goto INSN_1833CCD43
        endif

		INSN_1833CCC8A:
		local1[4] = serverFrame

		System.String string = System.String.Format("StartTime: {0}, EndTime: {1}, Delta: {2}, ClientFrame: {3}, ServerFrame: {4}", local1) //(String format, Object[] args)
		return string
		throw new System.NullReferenceException()

		INSN_1833CCCC3:

		INSN_1833CCCE3:

		INSN_1833CCD03:

		INSN_1833CCD23:

		INSN_1833CCD43:


