Type: SequenceGraphData


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphData
	System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceGraphNode> get_GraphNodes()
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceGraphNode> _GraphNodes = this._GraphNodes
		return _GraphNodes



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphData
	Stunlock.Sequencer.GraphPlaybackType get_PlaybackType()
		Stunlock.Sequencer.GraphPlaybackType _PlaybackType = this._PlaybackType
		return _PlaybackType



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphData
	System.Int32 get_NodeCount()
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceGraphNode> _GraphNodes = this._GraphNodes

		if (_GraphNodes != 0)
		    System.Int32 _size = _GraphNodes._size
		    return _size
		endif
        
		return _GraphNodes



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphData
	System.Void Create()
		System.Int32 2 = 2

		ProjectM.Sequencer.SequenceGraphNode sequenceGraphNode = this.AddNode(2, null) //(GraphFunction nodeType, Vector2 position)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphData
	ProjectM.Sequencer.SequenceGraphNode AddNode(ProjectM.Sequencer.GraphFunction nodeType, UnityEngine.Vector2 position)
		System.Int32 local3 = nodeType.value__

		ProjectM.Sequencer.SequenceGraphNode sequenceGraphNode = this.CreateFromNodeType()

		if (sequenceGraphNode != 0)
		    sequenceGraphNode._Position = position
		    sequenceGraphNode._Position.y = 0
		    System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceGraphNode> _GraphNodes = this._GraphNodes

		    _GraphNodes.Add(sequenceGraphNode) //(T item)
		endif
        
		return sequenceGraphNode
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphData
	ProjectM.Sequencer.SequenceGraphNode CreateFromNodeType(ProjectM.Sequencer.GraphFunction nodeType)
		System.Int32 local2 = nodeType.value__
		System.Int32 local3 = local2 - 1

		if (local3 <= 50)
		     += constant54
		    ProjectM.Sequencer.SequenceGraphNode_InValue sequenceGraphNode_InValue = new ProjectM.Sequencer.SequenceGraphNode_InValue()
		    ulong local5 = 0

		    UnityEngine.Vector2 zero = UnityEngine.Vector2.zero

		    sequenceGraphNode_InValue..ctor()
		    ulong local8 = 0
		    Stunlock.Sequencer.BlackboardRegisterType[] local9 = new Stunlock.Sequencer.BlackboardRegisterType[local8]
		    System.Int32 1 = 1

		    sequenceGraphNode_InValue.InitSockets(local9, 1) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		    sequenceGraphNode_InValue._ValueType = 1

		    sequenceGraphNode_InValue.UpdateOutSockets()
		    sequenceGraphNode_InValue._ValueName = "Input"
		    return sequenceGraphNode_InValue
		    ProjectM.Sequencer.SequenceGraphNode_OutValue sequenceGraphNode_OutValue = new ProjectM.Sequencer.SequenceGraphNode_OutValue()
		    ulong local13 = 0

		    UnityEngine.Vector2 zero2 = UnityEngine.Vector2.zero

		    sequenceGraphNode_OutValue..ctor()
		    System.Int64 local16 = 1
		    Stunlock.Sequencer.BlackboardRegisterType[] local17 = new Stunlock.Sequencer.BlackboardRegisterType[1]
		    local17[0] = 1
		    ulong local19 = 0

		    sequenceGraphNode_OutValue.InitSockets(local17, local19) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		    sequenceGraphNode_OutValue._ValueType = 1

		    sequenceGraphNode_OutValue.UpdateInSockets()
		    sequenceGraphNode_OutValue._ValueName = "Output"
		    return sequenceGraphNode_OutValue
		    ProjectM.Sequencer.SequenceGraphNode_DebugValue sequenceGraphNode_DebugValue = new ProjectM.Sequencer.SequenceGraphNode_DebugValue()
		    ulong local22 = 0

		    UnityEngine.Vector2 zero3 = UnityEngine.Vector2.zero

		    sequenceGraphNode_DebugValue..ctor()
		    System.Int64 local25 = 1
		    Stunlock.Sequencer.BlackboardRegisterType[] local26 = new Stunlock.Sequencer.BlackboardRegisterType[1]
		    local26[0] = 1
		    ulong local28 = 0

		    sequenceGraphNode_DebugValue.InitSockets(local26, local28) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		    sequenceGraphNode_DebugValue._ValueType = 1

		    sequenceGraphNode_DebugValue.UpdateInSockets()
		    sequenceGraphNode_DebugValue._ValueName = "Debug"
		    return sequenceGraphNode_DebugValue
		    ProjectM.Sequencer.SequenceGraphNode_GraphTimeValue sequenceGraphNode_GraphTimeValue = new ProjectM.Sequencer.SequenceGraphNode_GraphTimeValue()
		    ulong local31 = 0

		    UnityEngine.Vector2 zero4 = UnityEngine.Vector2.zero

		    sequenceGraphNode_GraphTimeValue..ctor(zero4) //(Vector2 position)
		    return sequenceGraphNode_GraphTimeValue
		    ProjectM.Sequencer.SequenceGraphNode_GraphDurationValue sequenceGraphNode_GraphDurationValue = new ProjectM.Sequencer.SequenceGraphNode_GraphDurationValue()
		    ulong local35 = 0

		    UnityEngine.Vector2 zero5 = UnityEngine.Vector2.zero

		    sequenceGraphNode_GraphDurationValue..ctor(zero5) //(Vector2 position)
		    return sequenceGraphNode_GraphDurationValue
		    ProjectM.Sequencer.SequenceGraphNode_LocalPlayerEntity sequenceGraphNode_LocalPlayerEntity = new ProjectM.Sequencer.SequenceGraphNode_LocalPlayerEntity()
		    ulong local39 = 0

		    UnityEngine.Vector2 zero6 = UnityEngine.Vector2.zero

		    sequenceGraphNode_LocalPlayerEntity..ctor(zero6) //(Vector2 position)
		    return sequenceGraphNode_LocalPlayerEntity
		    ProjectM.Sequencer.SequenceGraphNode_CameraTargetEntity sequenceGraphNode_CameraTargetEntity = new ProjectM.Sequencer.SequenceGraphNode_CameraTargetEntity()
		    ulong local43 = 0

		    UnityEngine.Vector2 zero7 = UnityEngine.Vector2.zero

		    sequenceGraphNode_CameraTargetEntity..ctor(zero7) //(Vector2 position)
		    return sequenceGraphNode_CameraTargetEntity
		    ProjectM.Sequencer.SequenceGraphNode_MousePosition sequenceGraphNode_MousePosition = new ProjectM.Sequencer.SequenceGraphNode_MousePosition()
		    ulong local47 = 0

		    UnityEngine.Vector2 zero8 = UnityEngine.Vector2.zero

		    sequenceGraphNode_MousePosition..ctor(zero8) //(Vector2 position)
		    return sequenceGraphNode_MousePosition
		    ProjectM.Sequencer.SequenceGraphNode_Add sequenceGraphNode_Add = new ProjectM.Sequencer.SequenceGraphNode_Add()
		    ulong local51 = 0

		    UnityEngine.Vector2 zero9 = UnityEngine.Vector2.zero

		    sequenceGraphNode_Add..ctor(zero8) //(Vector2 position)
		    System.Int64 local54 = 2
		    Stunlock.Sequencer.BlackboardRegisterType[] local55 = new Stunlock.Sequencer.BlackboardRegisterType[2]
		    local55[0] = 1
		    local55[0] = 1
		    System.Int32 1 = 1

		    sequenceGraphNode_Add.InitSockets(local55, 1) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		    return sequenceGraphNode_Add
		    ProjectM.Sequencer.SequenceGraphNode_Subtract sequenceGraphNode_Subtract = new ProjectM.Sequencer.SequenceGraphNode_Subtract()
		    ulong local58 = 0

		    UnityEngine.Vector2 zero10 = UnityEngine.Vector2.zero

		    sequenceGraphNode_Subtract..ctor()
		    System.Int64 local61 = 2
		    Stunlock.Sequencer.BlackboardRegisterType[] local62 = new Stunlock.Sequencer.BlackboardRegisterType[2]
		    local62[0] = 1
		    ProjectM.Sequencer.SequenceGraphNode_Multiply sequenceGraphNode_Multiply = new ProjectM.Sequencer.SequenceGraphNode_Multiply()
		    ulong local64 = 0

		    UnityEngine.Vector2 zero11 = UnityEngine.Vector2.zero

		    sequenceGraphNode_Multiply..ctor()
		    System.Int64 local67 = 2
		    Stunlock.Sequencer.BlackboardRegisterType[] local68 = new Stunlock.Sequencer.BlackboardRegisterType[2]
		    local68[0] = 1
		    ProjectM.Sequencer.SequenceGraphNode_Divide sequenceGraphNode_Divide = new ProjectM.Sequencer.SequenceGraphNode_Divide()
		    ulong local70 = 0

		    UnityEngine.Vector2 zero12 = UnityEngine.Vector2.zero

		    sequenceGraphNode_Divide..ctor()
		    System.Int64 local73 = 2
		    Stunlock.Sequencer.BlackboardRegisterType[] local74 = new Stunlock.Sequencer.BlackboardRegisterType[2]
		    local74[0] = 1
		    ProjectM.Sequencer.SequenceGraphNode_Invert sequenceGraphNode_Invert = new ProjectM.Sequencer.SequenceGraphNode_Invert()
		    ulong local76 = 0

		    UnityEngine.Vector2 zero13 = UnityEngine.Vector2.zero

		    sequenceGraphNode_Invert..ctor()
		    System.Int64 local79 = 1
		    Stunlock.Sequencer.BlackboardRegisterType[] local80 = new Stunlock.Sequencer.BlackboardRegisterType[1]
		    local80[0] = 1
		    System.Int32 1 = 1

		    sequenceGraphNode_Invert.InitSockets(local80, 1) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		    return sequenceGraphNode_Invert
		    ProjectM.Sequencer.SequenceGraphNode_ABS sequenceGraphNode_ABS = new ProjectM.Sequencer.SequenceGraphNode_ABS()
		    ulong local83 = 0

		    UnityEngine.Vector2 zero14 = UnityEngine.Vector2.zero

		    sequenceGraphNode_ABS..ctor()
		    System.Int64 local86 = 1
		    Stunlock.Sequencer.BlackboardRegisterType[] local87 = new Stunlock.Sequencer.BlackboardRegisterType[1]
		    ProjectM.Sequencer.SequenceGraphNode_SquareRoot sequenceGraphNode_SquareRoot = new ProjectM.Sequencer.SequenceGraphNode_SquareRoot()
		    ulong local89 = 0

		    UnityEngine.Vector2 zero15 = UnityEngine.Vector2.zero

		    sequenceGraphNode_SquareRoot..ctor()
		    System.Int64 local92 = 1
		    Stunlock.Sequencer.BlackboardRegisterType[] local93 = new Stunlock.Sequencer.BlackboardRegisterType[1]
		    ProjectM.Sequencer.SequenceGraphNode_Lerp sequenceGraphNode_Lerp = new ProjectM.Sequencer.SequenceGraphNode_Lerp()
		    ulong local95 = 0

		    UnityEngine.Vector2 zero16 = UnityEngine.Vector2.zero

		    sequenceGraphNode_Lerp..ctor()
		    System.Int64 local98 = 3
		    Stunlock.Sequencer.BlackboardRegisterType[] local99 = new Stunlock.Sequencer.BlackboardRegisterType[3]

		    local99 = new Stunlock.Sequencer.BlackboardRegisterType[] {1, 1, 1}
		    System.Int32 1 = 1

		    sequenceGraphNode_Lerp.InitSockets(local99, 1) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		    return sequenceGraphNode_Lerp
		    ProjectM.Sequencer.SequenceGraphNode_RotateVector sequenceGraphNode_RotateVector = new ProjectM.Sequencer.SequenceGraphNode_RotateVector()
		    ulong local103 = 0

		    UnityEngine.Vector2 zero17 = UnityEngine.Vector2.zero

		    sequenceGraphNode_RotateVector..ctor()
		    System.Int64 local106 = 2
		    Stunlock.Sequencer.BlackboardRegisterType[] local107 = new Stunlock.Sequencer.BlackboardRegisterType[2]
		    local107[0] = 9
		    local107[0] = 3
		    System.Int32 1 = 1

		    sequenceGraphNode_RotateVector.InitSockets(local107, 1) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		    return sequenceGraphNode_RotateVector
		    ProjectM.Sequencer.SequenceGraphNode_Min sequenceGraphNode_Min = new ProjectM.Sequencer.SequenceGraphNode_Min()
		    ulong local110 = 0

		    UnityEngine.Vector2 zero18 = UnityEngine.Vector2.zero

		    sequenceGraphNode_Min..ctor()
		    System.Int64 local113 = 2
		    Stunlock.Sequencer.BlackboardRegisterType[] local114 = new Stunlock.Sequencer.BlackboardRegisterType[2]
		    local114[0] = 1
		    ProjectM.Sequencer.SequenceGraphNode_Max sequenceGraphNode_Max = new ProjectM.Sequencer.SequenceGraphNode_Max()
		    ulong local116 = 0

		    UnityEngine.Vector2 zero19 = UnityEngine.Vector2.zero

		    sequenceGraphNode_Max..ctor()
		    System.Int64 local119 = 2
		    Stunlock.Sequencer.BlackboardRegisterType[] local120 = new Stunlock.Sequencer.BlackboardRegisterType[2]
		    local120[0] = 1
		    ProjectM.Sequencer.SequenceGraphNode_Split sequenceGraphNode_Split = new ProjectM.Sequencer.SequenceGraphNode_Split()
		    ulong local122 = 0

		    UnityEngine.Vector2 zero20 = UnityEngine.Vector2.zero

		    if (constant202 == 0)
		    endif
            

		    sequenceGraphNode_Split..ctor()
		    System.Int64 local125 = 1
		    Stunlock.Sequencer.BlackboardRegisterType[] local126 = new Stunlock.Sequencer.BlackboardRegisterType[1]
		    local126[0] = 4
		    System.Int32 4 = 4

		    sequenceGraphNode_Split.InitSockets(local126, 4) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		    return sequenceGraphNode_Split
		    ProjectM.Sequencer.SequenceGraphNode_Combine sequenceGraphNode_Combine = new ProjectM.Sequencer.SequenceGraphNode_Combine()
		    ulong local129 = 0

		    UnityEngine.Vector2 zero21 = UnityEngine.Vector2.zero

		    sequenceGraphNode_Combine..ctor()
		    System.Int64 local132 = 4
		    Stunlock.Sequencer.BlackboardRegisterType[] local133 = new Stunlock.Sequencer.BlackboardRegisterType[4]

		    local133 = new Stunlock.Sequencer.BlackboardRegisterType[] {1, 1, 1, 1}
		    System.Int32 3 = 3

		    sequenceGraphNode_Combine.InitSockets(local133, 3) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		    return sequenceGraphNode_Combine
		    ProjectM.Sequencer.SequenceGraphNode_Length sequenceGraphNode_Length = new ProjectM.Sequencer.SequenceGraphNode_Length()
		    ulong local137 = 0

		    UnityEngine.Vector2 zero22 = UnityEngine.Vector2.zero

		    sequenceGraphNode_Length..ctor()
		    System.Int64 local140 = 1
		    Stunlock.Sequencer.BlackboardRegisterType[] local141 = new Stunlock.Sequencer.BlackboardRegisterType[1]
		    local141[0] = 2
		    System.Int32 1 = 1

		    sequenceGraphNode_Length.InitSockets(local141, 1) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		    return sequenceGraphNode_Length
		    ProjectM.Sequencer.SequenceGraphNode_Normalize sequenceGraphNode_Normalize = new ProjectM.Sequencer.SequenceGraphNode_Normalize()
		    ulong local144 = 0

		    UnityEngine.Vector2 zero23 = UnityEngine.Vector2.zero

		    sequenceGraphNode_Normalize..ctor()
		    System.Int64 local147 = 1
		    Stunlock.Sequencer.BlackboardRegisterType[] local148 = new Stunlock.Sequencer.BlackboardRegisterType[1]
		    ProjectM.Sequencer.SequenceGraphNode_DirectionToQuaternion sequenceGraphNode_DirectionToQuaternion = new ProjectM.Sequencer.SequenceGraphNode_DirectionToQuaternion()
		    ulong local150 = 0

		    UnityEngine.Vector2 zero24 = UnityEngine.Vector2.zero

		    sequenceGraphNode_DirectionToQuaternion..ctor()
		    System.Int64 local153 = 1
		    Stunlock.Sequencer.BlackboardRegisterType[] local154 = new Stunlock.Sequencer.BlackboardRegisterType[1]
		    local154[0] = 3
		    System.Int32 1 = 1

		    sequenceGraphNode_DirectionToQuaternion.InitSockets(local154, 1) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		    return sequenceGraphNode_DirectionToQuaternion
		    ProjectM.Sequencer.SequenceGraphNode_QuaternionToDirection sequenceGraphNode_QuaternionToDirection = new ProjectM.Sequencer.SequenceGraphNode_QuaternionToDirection()
		    ulong local157 = 0

		    UnityEngine.Vector2 zero25 = UnityEngine.Vector2.zero

		    sequenceGraphNode_QuaternionToDirection..ctor()
		    System.Int64 local160 = 1
		    Stunlock.Sequencer.BlackboardRegisterType[] local161 = new Stunlock.Sequencer.BlackboardRegisterType[1]
		    local161[0] = 9
		    System.Int32 1 = 1

		    sequenceGraphNode_QuaternionToDirection.InitSockets(local161, 1) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		    return sequenceGraphNode_QuaternionToDirection
		    ProjectM.Sequencer.SequenceGraphNode_EulerToQuaternion sequenceGraphNode_EulerToQuaternion = new ProjectM.Sequencer.SequenceGraphNode_EulerToQuaternion()
		    ulong local164 = 0

		    UnityEngine.Vector2 zero26 = UnityEngine.Vector2.zero

		    sequenceGraphNode_EulerToQuaternion..ctor()
		    System.Int64 local167 = 1
		    Stunlock.Sequencer.BlackboardRegisterType[] local168 = new Stunlock.Sequencer.BlackboardRegisterType[1]
		    ProjectM.Sequencer.SequenceGraphNode_AxisAngleToQuaternion sequenceGraphNode_AxisAngleToQuaternion = new ProjectM.Sequencer.SequenceGraphNode_AxisAngleToQuaternion()
		    ulong local170 = 0

		    UnityEngine.Vector2 zero27 = UnityEngine.Vector2.zero

		    sequenceGraphNode_AxisAngleToQuaternion..ctor()
		    System.Int64 local173 = 2
		    Stunlock.Sequencer.BlackboardRegisterType[] local174 = new Stunlock.Sequencer.BlackboardRegisterType[2]
		    local174[0] = 3
		    ProjectM.Sequencer.SequenceGraphNode_FloatToInt sequenceGraphNode_FloatToInt = new ProjectM.Sequencer.SequenceGraphNode_FloatToInt()
		    ulong local176 = 0

		    UnityEngine.Vector2 zero28 = UnityEngine.Vector2.zero

		    sequenceGraphNode_FloatToInt..ctor()
		    System.Int64 local179 = 1
		    Stunlock.Sequencer.BlackboardRegisterType[] local180 = new Stunlock.Sequencer.BlackboardRegisterType[1]
		    ProjectM.Sequencer.SequenceGraphNode_IntToFloat sequenceGraphNode_IntToFloat = new ProjectM.Sequencer.SequenceGraphNode_IntToFloat()
		    ulong local182 = 0

		    UnityEngine.Vector2 zero29 = UnityEngine.Vector2.zero

		    sequenceGraphNode_IntToFloat..ctor()
		    System.Int64 local185 = 1
		    Stunlock.Sequencer.BlackboardRegisterType[] local186 = new Stunlock.Sequencer.BlackboardRegisterType[1]
		    local186[0] = 5
		    System.Int32 1 = 1

		    sequenceGraphNode_IntToFloat.InitSockets(local186, 1) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		    return sequenceGraphNode_IntToFloat
		    ProjectM.Sequencer.SequenceGraphNode_LookRotation sequenceGraphNode_LookRotation = new ProjectM.Sequencer.SequenceGraphNode_LookRotation()
		    ulong local189 = 0

		    UnityEngine.Vector2 zero30 = UnityEngine.Vector2.zero

		    sequenceGraphNode_LookRotation..ctor()
		    System.Int64 local192 = 2
		    Stunlock.Sequencer.BlackboardRegisterType[] local193 = new Stunlock.Sequencer.BlackboardRegisterType[2]
		    local193[0] = 3
		    ProjectM.Sequencer.SequenceGraphNode_GetHealthFromEntity sequenceGraphNode_GetHealthFromEntity = new ProjectM.Sequencer.SequenceGraphNode_GetHealthFromEntity()
		    ulong local195 = 0

		    UnityEngine.Vector2 zero31 = UnityEngine.Vector2.zero

		    sequenceGraphNode_GetHealthFromEntity..ctor()
		    System.Int64 local198 = 1
		    Stunlock.Sequencer.BlackboardRegisterType[] local199 = new Stunlock.Sequencer.BlackboardRegisterType[1]
		    local199[0] = 10
		    System.Int32 3 = 3

		    sequenceGraphNode_GetHealthFromEntity.InitSockets(local199, 3) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		    return sequenceGraphNode_GetHealthFromEntity
		    ProjectM.Sequencer.SequenceGraphNode_SubGraph sequenceGraphNode_SubGraph = new ProjectM.Sequencer.SequenceGraphNode_SubGraph()
		    ulong local202 = 0

		    UnityEngine.Vector2 zero32 = UnityEngine.Vector2.zero

		    sequenceGraphNode_SubGraph..ctor()
		    ulong local205 = 0
		    Stunlock.Sequencer.BlackboardRegisterType[] local206 = new Stunlock.Sequencer.BlackboardRegisterType[local205]
		    ulong local208 = 0

		    sequenceGraphNode_SubGraph.InitSockets(local206, local208) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		    return sequenceGraphNode_SubGraph
		    ProjectM.Sequencer.SequenceGraphNode_TranslationFromEntity sequenceGraphNode_TranslationFromEntity = new ProjectM.Sequencer.SequenceGraphNode_TranslationFromEntity()
		    ulong local210 = 0

		    UnityEngine.Vector2 zero33 = UnityEngine.Vector2.zero

		    sequenceGraphNode_TranslationFromEntity..ctor()
		    System.Int64 local213 = 1
		    Stunlock.Sequencer.BlackboardRegisterType[] local214 = new Stunlock.Sequencer.BlackboardRegisterType[1]
		    local214[0] = 10
		    System.Int32 2 = 2

		    sequenceGraphNode_TranslationFromEntity.InitSockets(local214, 2) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		    return sequenceGraphNode_TranslationFromEntity
		    ProjectM.Sequencer.SequenceGraphNode_LifeTimeFromEntity sequenceGraphNode_LifeTimeFromEntity = new ProjectM.Sequencer.SequenceGraphNode_LifeTimeFromEntity()
		    ulong local217 = 0

		    UnityEngine.Vector2 zero34 = UnityEngine.Vector2.zero



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphData
	System.Boolean TryGetNodeByGuid(System.String guid, ProjectM.Sequencer.SequenceGraphNode& node)
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceGraphNode> _GraphNodes = this._GraphNodes

		if (_GraphNodes != 0)

		    if ( > local4)

		        System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		        System.Boolean boolean = .MoveNext()

		        if (boolean != False)
		              = local4.
		            System.Int32 3 = 3

		            System.Boolean boolean2 = .Equals(guid, 3) //(String value, StringComparison comparisonType)

		            if (boolean2 != False)
		                node. = local4
		                local6 += 1
		            else
		                local6 += 1
		            endif
                    

		            .Dispose()

		            if (constant21 != 0)
                        goto INSN_184CC0F16
                    endif

		            if (local6 == 0)
                        goto INSN_184CC0EE3
                    endif
		            System.Int32 -1 = 4294967295

		            if ( != 96)
                        goto INSN_184CC0EE3
                    endif
		        else
		            node. = local6
		            ulong local18 = 0
		        endif
                
		        return local18
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_184CC0F16:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphData
	System.Boolean TryGetSocketFromConnectionData(ProjectM.Sequencer.GraphSocketConnection connection, ProjectM.Sequencer.IGraphNodeSocket& socket)
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0

		System.Boolean boolean = this.TryGetNodeByGuid()

		if (boolean != False)
		      = local4.

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 != False)
		        System.Int32 3 = 3
		        System.String _SocketGuid = connection._SocketGuid

		        System.Boolean boolean3 = boolean2.Equals(_SocketGuid, 3) //(String value, StringComparison comparisonType)

		        if (boolean3 != False)
		            socket. = local5
		            local4 += 1
		        else
		            local4 += 1
		        endif
                

		        .Dispose()

		        if (constant27 != 0)
                    goto INSN_184CC145A
                endif

		        if (local4 == 0)
                    goto INSN_184CC1427
                endif
		        System.Int32 -1 = 4294967295

		        if ( != 97)
                    goto INSN_184CC1427
                endif
		    else
		        socket. = local4
		        ulong local20 = 0
		    endif
            
		    return local20
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_184CC145A:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphData
	System.Boolean NodeHasAnyConnections(ProjectM.Sequencer.SequenceGraphNode node)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket> _InSockets = node._InSockets

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    System.Boolean hasConnection = local2.HasConnection

		    if (hasConnection != False)
		        local3 += 1
		    else
		        local3 += 1
		    endif
            

		    .Dispose()

		    if (constant23 != 0)
                goto INSN_184CC0388
            endif

		    if (local3 == 0)
                goto INSN_184CC028A
            endif
		    System.Int32 -1 = 4294967295

		    if (constant25 == 125)
                goto INSN_184CC035C
            endif

		    INSN_184CC028A:

		    System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 == False)
                goto INSN_184CC0315
            endif

		    System.Boolean boolean3 = .NodeHasAnyConnectionToAnyOfTheseSockets()

		    if (boolean3 == False)
                goto INSN_184CC02C0
            endif
		    local13 += 1

		    INSN_184CC0315:
		    local13 += 1

		    .Dispose()

		    if (constant40 != 0)
                goto INSN_184CC0399
            endif

		    if (local13 == 0)
                goto INSN_184CC0378
            endif
		    System.Int32 local22 = local13 - 1

		    if ( != 125)
                goto INSN_184CC0378
            endif

		    INSN_184CC035C:
		    return local19

		    INSN_184CC0378:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_184CC0388:
		    throw new System.NullReferenceException()

		    INSN_184CC0399:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphData
	System.Boolean NodeHasAnyConnectionToAnyOfTheseSockets(ProjectM.Sequencer.SequenceGraphNode node, System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> outSockets)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket> _InSockets = node._InSockets

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    ProjectM.Sequencer.SequenceGraphData/<>c__DisplayClass14_0 enumeratorInstance = new ProjectM.Sequencer.SequenceGraphData/<>c__DisplayClass14_0()

		    enumeratorInstance..ctor()
		    enumeratorInstance.inSocket = local3
		    System.Func`2<ProjectM.Sequencer.GraphNodeOutSocket,System.Boolean> func = new System.Func`2<ProjectM.Sequencer.GraphNodeOutSocket,System.Boolean>()

		    func..ctor(enumeratorInstance, {'<NodeHasAnyConnectionToAnyOfTheseSockets>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    System.Boolean boolean2 = System.Linq.Enumerable.Any<ProjectM.Sequencer.GraphNodeOutSocket>(outSockets, func) //(IEnumerable`1 source, Func`2 predicate)

		    if (boolean2 != False)
		        local5 += 1
		    else
		        local5 += 1
		    endif
            

		    .Dispose()

		    if (constant29 != 0)
                goto INSN_184CC00BD
            endif

		    if (local5 == 0)
                goto INSN_184CC00AD
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 84)
                goto INSN_184CC00AD
            endif
		    return local4

		    INSN_184CC00AD:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_184CC00BD:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphData
	System.Boolean SetSocketType(ProjectM.Sequencer.SequenceGraphNode node, ProjectM.Sequencer.IGraphNodeSocket socket, Stunlock.Sequencer.BlackboardRegisterType newSocketType, System.Int32 index)
		System.Int32 local5 = newSocketType.value__

		Stunlock.Sequencer.BlackboardRegisterType[] blackboardRegisterTypeArray = node.ValidSocketInTypes()

		System.Boolean boolean = System.Linq.Enumerable.Contains<Stunlock.Sequencer.BlackboardRegisterType>()

		if (boolean != False)

		    if (socket != 0)
		        //UNKNOWN CLASS OFFSET READ HERE
		        ulong local8 = 0

		        if (socket != 0)
		            System.Action`1<System.Collections.Generic.List`1<System.String>> action = new System.Action`1<System.Collections.Generic.List`1<System.String>>()

		            action..ctor(this, {'<SetSocketType>b__15_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		            System.Boolean boolean2 = node.SetSocketType()
		        endif
                
		        return True
		    endif
            
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphData
	System.Void DisconnectTheseOutSockets(System.Collections.Generic.List`1<System.String> sockets)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    System.Boolean boolean2 = .TryGetOutSocket(local2, local3) //(String socketGuid, GraphNodeOutSocket& socket)

		    if (boolean2 != False)
		          = local3.

		        System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		        System.Boolean boolean3 = .MoveNext()

		        if (boolean3 == False)
                    goto INSN_184CBF67B
                endif
		          = local2.

		        System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()

		        System.Boolean boolean4 = .MoveNext()

		        if (boolean4 == False)
                    goto INSN_184CBF612
                endif
		          = local2.

		        System.Boolean boolean5 = .SocketIs()

		        if (boolean5 == False)
                    goto INSN_184CBF5C0
                endif

		        local2.Disconnect()

		        INSN_184CBF612:
		        local3 += 1

		        .Dispose()

		        if (constant45 != 0)
                    goto INSN_184CBF724
                endif

		        if (local3 == 0)
                    goto INSN_184CBF560
                endif
		        System.Int32 -1 = 4294967295

		        if ( != 137)
                    goto INSN_184CBF560
                endif

		        INSN_184CBF67B:
		        local20 += 1

		        .Dispose()

		        if (constant52 != 0)
                    goto INSN_184CBF739
                endif

		        if (local20 != 0)
		            System.Int32 local22 = local20 - 1

		            if ( == 162)
		            endif
                    

		            .Dispose()

		            if (constant58 != 0)
                        goto INSN_184CBF74E
                    endif
		            return
		            throw new System.NullReferenceException()

		            INSN_184CBF724:
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_184CBF739:
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_184CBF74E:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphData
	System.Boolean CanConnect(ProjectM.Sequencer.IGraphNodeSocket toSocket, ProjectM.Sequencer.IGraphNodeSocket fromSocket)
		System.Boolean local5 = IGraphNodeSocket == IGraphNodeSocket
		return local5
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphData
	System.Void MakeConnection(ProjectM.Sequencer.IGraphNodeSocket toSocket, ProjectM.Sequencer.IGraphNodeSocket fromSocket)
		ulong local3 = 0

		if (toSocket != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local4 = 0

		    if (toSocket != 0)

		        System.Boolean boolean = this.TryGetSocketParent(local4, local3) //(String socketGuid, SequenceGraphNode& node)

		        if (boolean != False)
		              = local3.
		            ulong local7 = 0

		            [instruction error - managed method being called is null]
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphData
	System.Boolean TryGetInSocket(System.String socketGuid, ProjectM.Sequencer.GraphNodeInSocket& socket)
		ulong local4 = 0
		ulong local6 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceGraphNode> _GraphNodes = this._GraphNodes

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local4.

		    System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 != False)
		          = local4.
		        System.Int32 3 = 3

		        System.Boolean boolean3 = .Equals(socketGuid, 3) //(String value, StringComparison comparisonType)

		        if (boolean3 != False)
		            socket. = local4
		            local6 += 1
		        else
		            local6 += 1
		        endif
                

		        .Dispose()

		        if (constant32 != 0)
                    goto INSN_184CC0D01
                endif

		        if (local6 != 0)
		            System.Int32 -1 = 4294967295

		            if (constant34 != 119)
                        goto INSN_184CC0C53
                    endif

		            INSN_184CC0C53:

		            if (constant34 == 89)
		            endif
                    
		            local6 += 1

		            .Dispose()

		            if (constant41 != 0)
                        goto INSN_184CC0D16
                    endif

		            if (local6 == 0)
                        goto INSN_184CC0CCD
                    endif
		            System.Int32 -1 = 4294967295

		            if ( != 119)
                        goto INSN_184CC0CCD
                    endif
		            return local4

		            INSN_184CC0CCD:
		            ulong local22 = 0
		            return local22
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_184CC0D01:
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_184CC0D16:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphData
	System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> GetInValueOutSockets()
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> list = new System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket>()

		list..ctor()
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceGraphNode> _GraphNodes = this._GraphNodes

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    System.Int32 int32 = local2.CompareTo()

		    if (int32 == 1)
		          = local2.

		        System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		        System.Boolean boolean2 = .MoveNext()

		        if (boolean2 == False)
                    goto INSN_184CBF9B4
                endif

		        list.Add(local2) //(T item)

		        INSN_184CBF9B4:
		        local3 += 1

		        .Dispose()

		        if (constant36 != 0)
                    goto INSN_184CBFA6F
                endif

		        if (local3 != 0)
		            System.Int32 -1 = 4294967295

		            if ( == 93)
		            endif
                    

		            .Dispose()

		            if (constant43 != 0)
                        goto INSN_184CBFA84
                    endif
		            return list
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_184CBFA6F:
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_184CBFA84:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphData
	System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket> GetOutValueInSockets()
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket> list = new System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket>()

		list..ctor()
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceGraphNode> _GraphNodes = this._GraphNodes

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    System.Int32 int32 = local2.CompareTo()

		    if (int32 == 2)
		          = local2.

		        System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		        System.Boolean boolean2 = .MoveNext()

		        if (boolean2 == False)
                    goto INSN_184CBFC74
                endif

		        list.Add(local2) //(T item)

		        INSN_184CBFC74:
		        local3 += 1

		        .Dispose()

		        if (constant36 != 0)
                    goto INSN_184CBFD2F
                endif

		        if (local3 != 0)
		            System.Int32 -1 = 4294967295

		            if ( == 93)
		            endif
                    

		            .Dispose()

		            if (constant43 != 0)
                        goto INSN_184CBFD44
                    endif
		            return list
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_184CBFD2F:
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_184CBFD44:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphData
	System.Collections.Generic.List`1<T> GetNodes()
		. = 18446744073709551614
		ulong local1 = 0
		  = new ()
		  = local1.
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceGraphNode> _GraphNodes = this._GraphNodes

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = boolean.
		      = boolean.

		    if ( == 1)
		    endif
            

		    if (boolean != False)

		        if (boolean == False)
                    goto INSN_18055FAFE
                endif
		          = boolean.
		    endif
            
		    ulong local8 = 0

		    if (local8 >= MoveNext)
                goto INSN_18055FA98
            endif
		    local8 += local8
		    local8 += 1

		    INSN_18055FA98:
		      = local8.

		    if (local7 != 0)
                goto INSN_18055FB0A
            endif
		     += constant28
		    local8 += 312
		    local8 += Enumerator
		    return local1
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_18055FAFE:

		    INSN_18055FB0A:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphData
	System.Boolean TryGetOutSocket(System.String socketGuid, ProjectM.Sequencer.GraphNodeOutSocket& socket)
		ulong local4 = 0
		ulong local6 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceGraphNode> _GraphNodes = this._GraphNodes

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local4.

		    System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 != False)
		          = local4.
		        System.Int32 3 = 3

		        System.Boolean boolean3 = .Equals(socketGuid, 3) //(String value, StringComparison comparisonType)

		        if (boolean3 != False)
		            socket. = local4
		            local6 += 1
		        else
		            local6 += 1
		        endif
                

		        .Dispose()

		        if (constant32 != 0)
                    goto INSN_184CC1211
                endif

		        if (local6 != 0)
		            System.Int32 -1 = 4294967295

		            if (constant34 != 119)
                        goto INSN_184CC1163
                    endif

		            INSN_184CC1163:

		            if (constant34 == 89)
		            endif
                    
		            local6 += 1

		            .Dispose()

		            if (constant41 != 0)
                        goto INSN_184CC1226
                    endif

		            if (local6 == 0)
                        goto INSN_184CC11DD
                    endif
		            System.Int32 -1 = 4294967295

		            if ( != 119)
                        goto INSN_184CC11DD
                    endif
		            return local4

		            INSN_184CC11DD:
		            ulong local22 = 0
		            return local22
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_184CC1211:
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_184CC1226:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphData
	System.Boolean TryGetSocketParent(System.String socketGuid, ProjectM.Sequencer.SequenceGraphNode& node)
		ulong local4 = 0
		ulong local6 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceGraphNode> _GraphNodes = this._GraphNodes

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local4.

		    System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 != False)
		        System.Int32 3 = 3

		        System.Boolean boolean3 = boolean2.Equals(socketGuid, 3) //(String value, StringComparison comparisonType)

		        if (boolean3 != False)
		            node. = local4
		            local6 += 1
		        else
		            local6 += 1
		        endif
                

		        .Dispose()

		        if (constant39 != 0)
                    goto INSN_184CC1922
                endif

		        if (local6 == 0)
                    goto INSN_184CC1747
                endif
		        System.Int32 -1 = 4294967295

		        if (constant41 != 193)
                    goto INSN_184CC173D
                endif

		        INSN_184CC173D:

		        INSN_184CC1747:
		          = local4.

		        System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()

		        System.Boolean boolean4 = .MoveNext()

		        if (boolean4 == False)
                    goto INSN_184CC1804
                endif
		        System.Int32 3 = 3

		        System.Boolean boolean5 = boolean4.Equals()

		        if (boolean5 == False)
                    goto INSN_184CC1784
                endif
		        local19 += 1

		        INSN_184CC1804:
		        local19 += 1

		        .Dispose()

		        if (constant63 != 0)
                    goto INSN_184CC1938
                endif

		        if (local19 != 0)
		            System.Int32 local28 = local19 - 1

		            if (constant65 != 193)
                        goto INSN_184CC186A
                    endif

		            INSN_184CC186A:

		            if (constant65 == 160)
		            endif
                    
		            local6 += 1

		            .Dispose()

		            if (constant71 != 0)
                        goto INSN_184CC1957
                    endif

		            if (local6 == 0)
                        goto INSN_184CC18EE
                    endif
		            System.Int32 -1 = 4294967295

		            if ( != 193)
                        goto INSN_184CC18EE
                    endif
		            return local4

		            INSN_184CC18EE:
		            ulong local31 = 0
		            return local31
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_184CC1922:
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_184CC1938:
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_184CC1957:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphData
	System.Void DeleteNode(ProjectM.Sequencer.SequenceGraphNode node)
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceGraphNode> _GraphNodes = this._GraphNodes

		System.Boolean boolean = _GraphNodes.Remove(node) //(T item)
		System.Int32 1 = 1

		this.RemoveConnections(node, 1) //(SequenceGraphNode node, DisconnectType disconnectType)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphData
	System.Void DuplicateNode(ProjectM.Sequencer.SequenceGraphNode node)

		ProjectM.Sequencer.GraphFunction nodeType = node.NodeType
		System.Int32 local6 = nodeType.value__

		ProjectM.Sequencer.SequenceGraphNode sequenceGraphNode = this.AddNode()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphData
	System.Void RemoveConnections(ProjectM.Sequencer.SequenceGraphNode node, ProjectM.Sequencer.DisconnectType disconnectType)
		. = 18446744073709551614
		System.Int32 local3 = disconnectType.value__
		ulong local4 = 0
		ulong local5 = 0

		if (local3 == -3)
		    System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket> _InSockets = node._InSockets

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)

		        local4.Disconnect()
		    endif
            
		    local5 += 1

		    .Dispose()

		    if (constant27 != 0)
                goto INSN_184CC0836
            endif

		    if (local5 == 0)
                goto INSN_184CC05A8
            endif
		    System.Int32 -1 = 4294967295
		endif
        

		if (local3 == 2)
            goto INSN_184CC05B6
        endif

		if (local3 != 1)
            goto INSN_184CC0821
        endif

		INSN_184CC05B6:
		System.String _Guid = node._Guid
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> _OutSockets = node._OutSockets

		System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_184CC07F9
        endif
		  = local4.

		System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()

		System.Boolean boolean3 = .MoveNext()

		if (boolean3 == False)
            goto INSN_184CC0793
        endif
		  = local4.

		System.Collections.Generic.List`1/Enumerator<T> enumerator4 = .GetEnumerator()

		System.Boolean boolean4 = .MoveNext()

		if (boolean4 == False)
            goto INSN_184CC0725
        endif
		  = local4.

		System.Boolean is = .Is()

		if (is == False)
            goto INSN_184CC06D0
        endif

		local4.Disconnect()

		INSN_184CC0725:
		local5 += 1

		.Dispose()

		if (constant64 != 0)
            goto INSN_184CC0853
        endif

		if (local5 == 0)
            goto INSN_184CC0672
        endif
		System.Int32 -1 = 4294967295

		if ( != 202)
            goto INSN_184CC0672
        endif

		INSN_184CC0793:
		local29 += 1

		.Dispose()

		if (constant71 != 0)
            goto INSN_184CC0868
        endif

		if (local29 == 0)
            goto INSN_184CC0600
        endif
		System.Int32 local31 = local29 - 1

		if ( != 227)
            goto INSN_184CC0600
        endif

		INSN_184CC07F9:

		.Dispose()

		if (constant77 != 0)
            goto INSN_184CC087D
        endif

		INSN_184CC0821:
		return
		throw new System.NullReferenceException()

		INSN_184CC0836:

		INSN_184CC0853:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_184CC0868:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_184CC087D:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphData
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceGraphNode> list = new System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceGraphNode>()

		list..ctor()
		this._GraphNodes = list

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphData
	System.String ProjectM.Sequencer.ISequenceEditorObject.get_name()

		System.String name = base.name
		return name



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphData
	System.Void <SetSocketType>b__15_0(System.Collections.Generic.List`1<System.String> changedSockets)

		this.DisconnectTheseOutSockets(changedSockets) //(List`1 sockets)
		return


