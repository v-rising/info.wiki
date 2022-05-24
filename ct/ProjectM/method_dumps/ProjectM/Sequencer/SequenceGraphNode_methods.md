Type: SequenceGraphNode


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode
	System.String get_Guid()
		System.String _Guid = this._Guid
		return _Guid



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode
	UnityEngine.Vector2 get_Position()
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode
	System.Void set_Position(UnityEngine.Vector2 value)
		this._Position = value
		this._Position.y = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode
	System.String get_DisplayName()

		ProjectM.Sequencer.GraphFunction nodeType = this.NodeType

		if (nodeType != 0)

		    System.String string = nodeType.ToString()
		    local4 = nodeType

		    System.String string2 = ProjectM.Sequencer.SequenceGraphHelper.ConvertCamelCase(string, True) //(String text, Boolean preserveAcronyms)
		    return string2
		endif
        
		return "ERROR - None!"
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode
	System.String get_TopbarClass()
		return ""



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode
	System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket> get_InSockets()
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket> _InSockets = this._InSockets
		return _InSockets



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode
	System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> get_OutSockets()
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> _OutSockets = this._OutSockets
		return _OutSockets



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode
	System.Void .ctor(UnityEngine.Vector2 position)
		ulong local2 = 0

		base..ctor()

		System.Guid guid = System.Guid.NewGuid()

		System.String string = .ToString()
		this._Guid = string
		this._Position = position
		this._Position.y = 0
		this._SetInitialDefaults = True
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode
	System.Void InitSockets(Stunlock.Sequencer.BlackboardRegisterType[] inTypes, System.Int32 outSize)
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket> list = new System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket>()
		System.Int32 length = inTypes.Length

		list..ctor(length) //(Int32 capacity)
		this._InSockets = list
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 length2 = inTypes.Length

		if (local6 < length2)
		    Stunlock.Sequencer.BlackboardRegisterType blackboardRegisterType = inTypes[local5]
		    ProjectM.Sequencer.GraphNodeInSocket graphNodeInSocket = new ProjectM.Sequencer.GraphNodeInSocket()
		    System.Int32 local11 = blackboardRegisterType.value__

		    graphNodeInSocket..ctor()

		    if (this._SetInitialDefaults != False)
		        System.Int32 local12 = blackboardRegisterType.value__

		        Stunlock.Sequencer.SocketDefaultValue defaultValueByType = .GetDefaultValueByType()
		        graphNodeInSocket._DefaultValue = constant21
		    endif
            
		    System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket> _InSockets = this._InSockets

		    _InSockets.Add(graphNodeInSocket) //(T item)
		    local5 += 1
		endif
        
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> list2 = new System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket>()

		list2..ctor(outSize) //(Int32 capacity)
		this._OutSockets = list2
		ulong local17 = 0

		if (outSize <= 0)
            goto INSN_18366C5D3
        endif
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> _OutSockets = this._OutSockets
		ProjectM.Sequencer.GraphNodeOutSocket graphNodeOutSocket = new ProjectM.Sequencer.GraphNodeOutSocket()

		graphNodeOutSocket..ctor(this) //(SequenceGraphNode node)

		_OutSockets.Add(graphNodeOutSocket) //(T item)
		local17 += 1

		INSN_18366C5D3:

		if (inTypes.Length == 0)
            goto INSN_18366C61A
        endif

		System.Boolean boolean = this.CalculateOutSocketTypes()

		INSN_18366C61A:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode
	Stunlock.Sequencer.SocketDefaultValue GetDefaultValueByType(System.Int32 index, Stunlock.Sequencer.BlackboardRegisterType socketType)

		Stunlock.Sequencer.SocketDefaultValue socketDefaultValue = Stunlock.Sequencer.BlackboardRegisterTypeMethods.BaseDefaultByType()
		this. = constant2
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode
	System.Boolean TryGetCustomContent(UnityEngine.UIElements.VisualElement& element)
		ulong local3 = 0
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode
	System.Collections.Generic.List`1<Stunlock.Sequencer.BlackboardRegisterType> ValidSocketInTypesAsList(System.Int32 index)

		Stunlock.Sequencer.BlackboardRegisterType[] blackboardRegisterTypeArray = this.ValidSocketInTypes(index) //(Int32 index)
		System.Collections.Generic.List`1<Stunlock.Sequencer.BlackboardRegisterType> list = new System.Collections.Generic.List`1<Stunlock.Sequencer.BlackboardRegisterType>()

		list..ctor()

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'BlackboardRegisterType' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Array values = System.Enum.GetValues(typeFromHandle) //(Type enumType)

		if (values != 0)
		    ulong local8 = 0
		      = values.

		    if (local8 < values)

		        System.Boolean boolean = System.Linq.Enumerable.Contains<Stunlock.Sequencer.BlackboardRegisterType>()

		        if (boolean != False)

		            list.Add()
		        endif
                
		        local8 += 1
		    endif
            
		    return list
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode
	System.Boolean IsValidSocketType(System.Int32 index, Stunlock.Sequencer.BlackboardRegisterType socketType)
		System.Int32 local3 = socketType.value__

		Stunlock.Sequencer.BlackboardRegisterType[] blackboardRegisterTypeArray = this.ValidSocketInTypes(index) //(Int32 index)
		index = local3

		System.Boolean boolean = System.Linq.Enumerable.Contains<Stunlock.Sequencer.BlackboardRegisterType>()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode
	System.Boolean CanChangeSocketInTypes(System.Int32 index, Stunlock.Sequencer.BlackboardRegisterType socketType)
		System.Int32 local3 = socketType.value__

		Stunlock.Sequencer.BlackboardRegisterType[] blackboardRegisterTypeArray = this.ValidSocketInTypes(index) //(Int32 index)
		index = local3

		System.Boolean boolean = System.Linq.Enumerable.Contains<Stunlock.Sequencer.BlackboardRegisterType>()
		System.Boolean local6 = boolean != False
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode
	System.Boolean SetSocketType(ProjectM.Sequencer.IGraphNodeSocket socket, Stunlock.Sequencer.BlackboardRegisterType newSocketType, System.Int32 index, System.Action`1<System.Collections.Generic.List`1<System.String>> onChanges)
		System.Int32 local5 = newSocketType.value__

		Stunlock.Sequencer.BlackboardRegisterType[] blackboardRegisterTypeArray = this.ValidSocketInTypes(index) //(Int32 index)
		index = local5

		System.Boolean boolean = System.Linq.Enumerable.Contains<Stunlock.Sequencer.BlackboardRegisterType>()

		if (boolean != False)
		    System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket> _InSockets = this._InSockets
		    System.Int32 _size = _InSockets._size
		    Stunlock.Sequencer.BlackboardRegisterType[] local11 = new Stunlock.Sequencer.BlackboardRegisterType[_size]

		    if (socket != 0)
		        //UNKNOWN CLASS OFFSET READ HERE
		        ulong local13 = 0

		        if (socket != 0)
		            _size = local5

		            System.Boolean boolean2 = this.CalculateInSocketTypes()

		            if (boolean2 != False)

		                if (constant17 != 0)

		                    .Invoke(local6) //(T obj)
		                endif
                        
		                System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket> _InSockets2 = this._InSockets
		                ulong local18 = 0
		                ulong local19 = 0
		                System.Int32 32 = 32

		                while (local19 < )
		                    ulong local20 = 0

		                    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                    T[] _items = _InSockets2._items
		                     local22 = _items[]
		                      = .
		                     += 8
		                    local19 = local18
		                    local18 += 1
		                    local11[0] = _items
		                    local19 = local18
		                    System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket> _InSockets3 = this._InSockets
		                endwhile
                        

		                if (local11.Length == 0)
                            goto INSN_1836708CE
                        endif

		                System.Boolean boolean3 = this.CalculateOutSocketTypes()

		                if (boolean3 == False)
                            goto INSN_1836708CE
                        endif

		                if (constant17 == 0)
                            goto INSN_1836708CE
                        endif

		                .Invoke(local24) //(T obj)

		                INSN_1836708CE:
		                System.Int64 local26 = 1
		                return local26
		            endif
                    
		            ulong local27 = 0
		            return local27
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode
	System.Boolean CalculateInSocketTypes(Stunlock.Sequencer.BlackboardRegisterType newSocketType, System.Int32 index, System.Collections.Generic.List`1<System.String>& changedSockets)
		System.Int32 local4 = newSocketType.value__
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor()
		changedSockets._items = list
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket> _InSockets = this._InSockets
		ulong local7 = 0
		System.Int32 32 = 32

		while (local7 < )
		    ulong local8 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = _InSockets._items
		     local10 = _items[]

		    if (local10.Length != local4)
		          = .

		        .Add(list) //(T item)

		        local10.set_SocketType()

		        Stunlock.Sequencer.SocketDefaultValue defaultValueByType = .GetDefaultValueByType()
		        local10. = constant21
		    endif
            
		    System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket> _InSockets2 = this._InSockets
		    local7 += 1
		     += 8
		endwhile
        
		System.Boolean local15 = "{il2cpp field on {'constant23' (constant value of type Cpp2IL.Core.Analysis.Il2CppClassIdentifier)}, offset 0x18}" > 0
		return local15
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode
	System.Void CalculateOutSocketTypes(Stunlock.Sequencer.BlackboardRegisterType[] socketTypes, System.Action`1<System.Collections.Generic.List`1<System.String>> onChanges)

		if (socketTypes.Length != 0)

		    System.Boolean boolean = this.CalculateOutSocketTypes()

		    if (boolean != False)

		        if (onChanges != 0)

		            onChanges.Invoke()
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode
	System.Boolean CalculateOutSocketTypes(Stunlock.Sequencer.BlackboardRegisterType[] socketTypes, System.Collections.Generic.List`1<System.String>& changedSockets)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor()
		changedSockets._items = list
		Stunlock.Sequencer.BlackboardRegisterType local6 = socketTypes[0]
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> _OutSockets = this._OutSockets

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    if ( != local6)
		          = local3.

		        .Add()
		    endif
            
		    local3. = local6
		endif
        

		.Dispose()

		if (local11 != 0)
            goto INSN_1836672D6
        endif
		System.Boolean local12 =  > 0
		return local12
		throw new System.NullReferenceException()

		INSN_1836672D6:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode
	System.String GetOverriddenInSocketName(ProjectM.Sequencer.GraphNodeInSocket outSocket)
		return ""



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode
	System.String GetOverriddenOutSocketName(ProjectM.Sequencer.GraphNodeOutSocket outSocket)
		return ""


