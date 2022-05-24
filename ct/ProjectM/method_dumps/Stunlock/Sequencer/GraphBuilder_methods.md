Type: GraphBuilder


	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.GraphBuilder
	System.String get_DurationParameterGuid()
		System.String DurationParameterGuid = this.<DurationParameterGuid>k__BackingField
		return DurationParameterGuid



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.GraphBuilder
	System.Void set_DurationParameterGuid(System.String value)
		this.<DurationParameterGuid>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.GraphBuilder
	System.String get_TimeParameterGuid()
		System.String TimeParameterGuid = this.<TimeParameterGuid>k__BackingField
		return TimeParameterGuid



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.GraphBuilder
	System.Void set_TimeParameterGuid(System.String value)
		this.<TimeParameterGuid>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.GraphBuilder
	System.Collections.Generic.IEnumerable`1<Stunlock.Sequencer.DebugGraphNode> get_DebugNodes()
		System.Collections.Generic.List`1<Stunlock.Sequencer.DebugGraphNode> _DebugNodes = this._DebugNodes
		return _DebugNodes



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.GraphBuilder
	System.Void .ctor(System.String durationParameterGuid, System.String timeParameterGuid)

		base..ctor()
		this.<DurationParameterGuid>k__BackingField = durationParameterGuid
		this.<TimeParameterGuid>k__BackingField = timeParameterGuid
		System.Collections.Generic.List`1<Stunlock.Sequencer.GraphNodeBase> list = new System.Collections.Generic.List`1<Stunlock.Sequencer.GraphNodeBase>()

		list..ctor(100) //(Int32 capacity)
		this._Nodes = list
		System.Collections.Generic.List`1<Stunlock.Sequencer.DebugGraphNode> list2 = new System.Collections.Generic.List`1<Stunlock.Sequencer.DebugGraphNode>()

		list2..ctor(100) //(Int32 capacity)
		this._DebugNodes = list2



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.GraphBuilder
	System.Void AddNode(Stunlock.Sequencer.GraphNodeBase node)
		System.Collections.Generic.List`1<Stunlock.Sequencer.GraphNodeBase> _Nodes = this._Nodes

		_Nodes.Add(node) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.GraphBuilder
	System.Void AddDebugNode(Stunlock.Sequencer.DebugGraphNode node)
		System.Collections.Generic.List`1<Stunlock.Sequencer.DebugGraphNode> _DebugNodes = this._DebugNodes

		_DebugNodes.Add()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.GraphBuilder
	System.Void Convert(Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.GraphProgramElement> programBuffer, Stunlock.Sequencer.BlackboardBuilder blackboardBuilder, System.String sequenceName)
		. = 18446744073709551614

		if (constant1 == 0)
		endif
        
		ulong local4 = 0
		ulong local5 = 0
		System.Int64 local7 = 0x800
		System.Int32 1 = 1
		System.Int32 2 = 2

		..ctor(local7, 2, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)

		..ctor(local4) //(NativeArray`1 programBuffer)
		System.Collections.Generic.List`1<Stunlock.Sequencer.GraphNodeBase> _Nodes = this._Nodes

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_181F9B77A
        endif

		System.String string = local4.ToString()

		if (string == 0)
            goto INSN_181F9B62E
        endif

		System.Int32 int32 = local4.CompareTo(blackboardBuilder) //(Object value)

		INSN_181F9B62E:
		System.Int64 local15 = 5
		System.String[] local16 = new System.String[5]
		local16[0] = "Sequence "
		local16[1] = sequenceName
		local16[2] = " has a Graph event with an node of type "

		System.Type type = local4.GetType()

		System.String name = type.Name
		local16[3] = name
		local16[4] = " that has invalid configuration."

		System.String string2 = System.String.Concat(local16) //(String[] values)

		UnityEngine.Debug.LogError(string2) //(Object message)

		INSN_181F9B77A:
		local5 += 1
		ulong local24 = 0

		.Dispose()

		if (local4 != 0)
            goto INSN_181F9B8FB
        endif

		if (local5 == 0)
            goto INSN_181F9B7D7
        endif
		System.Int32 -1 = 4294967295

		INSN_181F9B7D7:

		local4.Write<System.Int32>(local4) //(T value)
		 += local4

		while (local24 < Write)

		    [instruction error - managed method being called is null]

		    System.Int32 int322 = .Add(local4) //(T elem)
		    local24 += 1
		endwhile
        
		throw new System.MissingMethodException()

		if (local4 != 0)
            goto INSN_181F9B90B
        endif
		return
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_181F9B8FB:
		throw new System.NullReferenceException()

		INSN_181F9B90B:


