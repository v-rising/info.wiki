Type: BehaviourTreeNodeAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
	System.Int32 get_ChildCount()
		System.Collections.Generic.List`1<ProjectM.Behaviours.BehaviourTreeNodeAuthoring> _Children = this._Children
		System.Int32 _size = _Children._size
		return _size
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
	System.Void .ctor(ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] children)
		System.Collections.Generic.List`1<ProjectM.Behaviours.BehaviourTreeNodeAuthoring> list = new System.Collections.Generic.List`1<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		list..ctor()
		this._Children = list
		System.Collections.Generic.List`1<System.Int32> list2 = new System.Collections.Generic.List`1<System.Int32>()

		list2..ctor()
		this._ReferencedBlackboardFields = list2

		base..ctor()
		System.Collections.Generic.List`1<ProjectM.Behaviours.BehaviourTreeNodeAuthoring> _Children = this._Children

		_Children.AddRange(children) //(IEnumerable`1 collection)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
	System.Void AddChild(ProjectM.Behaviours.BehaviourTreeNodeAuthoring child)
		System.Collections.Generic.List`1<ProjectM.Behaviours.BehaviourTreeNodeAuthoring> _Children = this._Children

		_Children.Add(child) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
	System.UInt16 Convert(ProjectM.Behaviours.BehaviourTreeBlobBuilder builder, Stunlock.Sequencer.BlackboardBuilder blackboardBuilder, System.UInt16 parentIndex)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0
		System.Collections.Generic.List`1<System.Int32> _ReferencedBlackboardFields = this._ReferencedBlackboardFields

		_ReferencedBlackboardFields.Clear()

		System.Byte[] byteArray = this.Serialize(blackboardBuilder) //(BlackboardBuilder blackboardBuilder)
		System.Collections.Generic.List`1<System.UInt16> list = new System.Collections.Generic.List`1<System.UInt16>()

		list..ctor()
		System.Collections.Generic.List`1<System.Int32> list2 = new System.Collections.Generic.List`1<System.Int32>()

		list2..ctor()

		ProjectM.Behaviours.BehaviourTreeNodeType nodeType = this.NodeType
		System.Int32 local11 = nodeType.value__
		ulong local12 = 0
		System.Collections.Generic.List`1<ProjectM.Behaviours.BehaviourTreeBlobBuilder/NodeData> nodes = builder.Nodes
		System.Int32 _size = nodes._size

		if (_size != 0xFFFF)
		    System.Collections.Generic.List`1<ProjectM.Behaviours.BehaviourTreeBlobBuilder/NodeData> nodes2 = builder.Nodes

		    nodes2.Add()
		    System.Collections.Generic.List`1<ProjectM.Behaviours.BehaviourTreeNodeAuthoring> _Children = this._Children

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)

		        System.UInt16 uInt16 = local4.Convert(builder, blackboardBuilder, _size) //(BehaviourTreeBlobBuilder builder, BlackboardBuilder blackboardBuilder, UInt16 parentIndex)

		        list.Add(uInt16) //(T item)
		    endif
            
		    local5 += 1

		    .Dispose()

		    if (byteArray != 0)
                goto INSN_180EAB21D
            endif

		    if (local5 == 0)
                goto INSN_180EAB149
            endif
		    System.Int32 -1 = 4294967295

		    INSN_180EAB149:

		    System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 == False)
                goto INSN_180EAB1B9
            endif

		    list2.Add(local4) //(T item)

		    INSN_180EAB1B9:

		    .Dispose()

		    if (byteArray != 0)
                goto INSN_180EAB22E
            endif
		    return _size
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_180EAB21D:
		    throw new System.NullReferenceException()

		    INSN_180EAB22E:
		endif
        

		System.String string = System.String.Format("BehaviourTreeBlobBuilder - Reached maximum capacity of ushort.MaxValue ({0}) nodes!", local34) //(String format, Object arg0)
		System.Exception exception = new System.Exception()

		exception..ctor(string) //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
	System.Void RegisterReferencedField(ProjectM.Behaviours.SharedField`1<T> field)
		System.Int32 local2 = field.BlackboardIndex
		System.Collections.Generic.List`1<System.Int32> _ReferencedBlackboardFields = this._ReferencedBlackboardFields

		_ReferencedBlackboardFields.Add(local2) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
	System.Void RegisterReferencedField(ProjectM.Behaviours.OptionalSharedField`1<T> field)

		if (field != 0)
		    System.Collections.Generic.List`1<System.Int32> _ReferencedBlackboardFields = this._ReferencedBlackboardFields
		    System.Boolean local3 = field.HasValue

		    _ReferencedBlackboardFields.Add(local3) //(T item)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
	System.Void RegisterReferencedField(ProjectM.Behaviours.PrivateField`1<T> field)
		System.Int32 local2 = field.BlackboardIndex
		System.Collections.Generic.List`1<System.Int32> _ReferencedBlackboardFields = this._ReferencedBlackboardFields

		_ReferencedBlackboardFields.Add(local2) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
	System.String NewGuid()
		ulong local1 = 0

		System.Guid guid = System.Guid.NewGuid()

		System.String string = .ToString()
		return string


