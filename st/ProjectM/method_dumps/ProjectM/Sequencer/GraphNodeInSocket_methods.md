Type: GraphNodeInSocket


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphNodeInSocket
	System.String get_Guid()
		System.String _Guid = this._Guid
		return _Guid



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphNodeInSocket
	System.Void SetGuidOverride(System.String guid)
		this._Guid = guid



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphNodeInSocket
	ProjectM.Sequencer.GraphSocketConnection get_Connection()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphNodeInSocket
	Stunlock.Sequencer.BlackboardRegisterType get_SocketType()
		Stunlock.Sequencer.BlackboardRegisterType _SocketType = this._SocketType
		return _SocketType



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphNodeInSocket
	System.Void set_SocketType(Stunlock.Sequencer.BlackboardRegisterType value)
		System.Int32 local2 = value.value__

		if (this._SocketType != value)
		    ProjectM.Sequencer.GraphSocketConnection _Connection = this._Connection

		    [instruction error - managed method being called is null]

		    if ( == 0)
		        System.String _SocketGuid = this._Connection._SocketGuid

		        [instruction error - managed method being called is null]

		        if ( == 0)
		            this._Connection = local9
		        endif
                
		        this._SocketType = local2
		        return
		    endif
            
		    this._SocketType = local2
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphNodeInSocket
	Stunlock.Sequencer.SocketDefaultValue get_DefaultValue()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphNodeInSocket
	System.Void set_DefaultValue(Stunlock.Sequencer.SocketDefaultValue value)
		this._DefaultValue = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphNodeInSocket
	System.Boolean get_HasConnection()
		ProjectM.Sequencer.GraphSocketConnection _Connection = this._Connection

		[instruction error - managed method being called is null]

		if ( != 0)
		    ulong local3 = 0
		    return local3
		endif
        
		System.String _SocketGuid = this._Connection._SocketGuid

		System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(_SocketGuid) //(String value)
		return isNullOrEmpty



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphNodeInSocket
	ProjectM.Sequencer.SequenceGraphNode get_Node()
		ProjectM.Sequencer.SequenceGraphNode _Node = this._Node
		return _Node



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphNodeInSocket
	System.Void .ctor(Stunlock.Sequencer.BlackboardRegisterType socketType, ProjectM.Sequencer.SequenceGraphNode node)
		System.Int32 local3 = socketType.value__

		if (constant1 == 0)
		endif
        
		ulong local4 = 0

		base..ctor()

		System.Guid guid = System.Guid.NewGuid()

		System.String string = .ToString()
		this._Guid = string
		this._Node = node
		this._SocketType = local3
		ulong local11 = 0
		this._Connection = local11
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphNodeInSocket
	System.Void Connect(ProjectM.Sequencer.GraphSocketConnection connection)
		this._Connection = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphNodeInSocket
	System.Void Disconnect()
		this._Connection = local2



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphNodeInSocket
	System.Single get_Float1Value()

		[instruction error - managed method being called is null]
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphNodeInSocket
	System.Void set_Float1Value(System.Single value)

		.Float1Value = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphNodeInSocket
	Unity.Mathematics.float2 get_Float2Value()

		[instruction error - managed method being called is null]
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphNodeInSocket
	System.Void set_Float2Value(Unity.Mathematics.float2 value)

		.Float2Value = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphNodeInSocket
	Unity.Mathematics.float3 get_Float3Value()

		[instruction error - managed method being called is null]
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphNodeInSocket
	System.Void set_Float3Value(Unity.Mathematics.float3 value)
		System.Single single = value.z

		[instruction error - managed method being called is null]
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphNodeInSocket
	Unity.Mathematics.float4 get_Float4Value()

		[instruction error - managed method being called is null]
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphNodeInSocket
	System.Void set_Float4Value(Unity.Mathematics.float4 value)

		[instruction error - managed method being called is null]
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphNodeInSocket
	System.Int32 get_Int1Value()

		[instruction error - managed method being called is null]
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphNodeInSocket
	System.Void set_Int1Value(System.Int32 value)

		[instruction error - managed method being called is null]
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphNodeInSocket
	Unity.Mathematics.int2 get_Int2Value()

		[instruction error - managed method being called is null]
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphNodeInSocket
	System.Void set_Int2Value(Unity.Mathematics.int2 value)

		[instruction error - managed method being called is null]
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphNodeInSocket
	Unity.Mathematics.int3 get_Int3Value()

		[instruction error - managed method being called is null]
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphNodeInSocket
	System.Void set_Int3Value(Unity.Mathematics.int3 value)
		System.Int32 int32 = value.z

		[instruction error - managed method being called is null]
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphNodeInSocket
	Unity.Mathematics.int4 get_Int4Value()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphNodeInSocket
	System.Void set_Int4Value(Unity.Mathematics.int4 value)
		this._DefaultValue = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphNodeInSocket
	Unity.Entities.Entity get_EntityValue()

		[instruction error - managed method being called is null]
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphNodeInSocket
	System.Void set_EntityValue(Unity.Entities.Entity value)

		[instruction error - managed method being called is null]
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphNodeInSocket
	Stunlock.Sequencer.HybridBoneEnum get_BoneValue()

		[instruction error - managed method being called is null]
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphNodeInSocket
	System.Void set_BoneValue(Stunlock.Sequencer.HybridBoneEnum value)

		[instruction error - managed method being called is null]
		return


