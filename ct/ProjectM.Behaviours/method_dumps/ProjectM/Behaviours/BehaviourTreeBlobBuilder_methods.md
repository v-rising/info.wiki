Type: BehaviourTreeBlobBuilder


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeBlobBuilder
	System.UInt16 AddNode(System.UInt16 parentNode, ProjectM.Behaviours.BehaviourTreeNodeType type, System.Byte[] blackboard, System.Collections.Generic.List`1<System.UInt16> children, System.Collections.Generic.List`1<System.Int32> referencedBehaviourTreeFields)
		System.Int32 local6 = type.value__
		ulong local7 = 0
		System.Collections.Generic.List`1<ProjectM.Behaviours.BehaviourTreeBlobBuilder/NodeData> nodes = this.Nodes
		System.Int32 _size = nodes._size

		if (_size != 0xFFFF)
		    System.Collections.Generic.List`1<ProjectM.Behaviours.BehaviourTreeBlobBuilder/NodeData> nodes2 = this.Nodes

		    nodes2.Add()
		    return _size
		    throw new System.NullReferenceException()
		endif
        

		System.String string = System.String.Format("BehaviourTreeBlobBuilder - Reached maximum capacity of ushort.MaxValue ({0}) nodes!", local15) //(String format, Object arg0)
		System.Exception exception = new System.Exception()

		exception..ctor(string) //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeBlobBuilder
	Unity.Entities.BlobAssetReference`1<ProjectM.Behaviours.BehaviourTreeBlob> CreateBlobAsset()
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 3 = 3

		..ctor(3, 0x10000) //(Allocator allocator, Int32 chunkSize)

		ProjectM.Behaviours.BehaviourTreeBlob behaviourTreeBlob = .ConstructRoot<ProjectM.Behaviours.BehaviourTreeBlob>()
		System.Collections.Generic.List`1<ProjectM.Behaviours.BehaviourTreeBlobBuilder/NodeData> nodes = this.Nodes

		Unity.Entities.BlobBuilderArray`1<ProjectM.Behaviours.BehaviourTreeNode> blobBuilderArray = .Allocate<ProjectM.Behaviours.BehaviourTreeNode>()
		System.Collections.Generic.List`1<ProjectM.Behaviours.BehaviourTreeBlobBuilder/NodeData> nodes2 = this.Nodes
		System.Int32 _size = nodes2._size

		if (local3 < _size)
		    ulong local13 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = nodes2._items
		    local3 += 1
		     local15 = _items[local3]
		     local16 = _items[local3]

		    ProjectM.Behaviours.BehaviourTreeNode item = .Item
		      = .

		    Unity.Entities.BlobBuilderArray`1<System.UInt16> blobBuilderArray2 = .Allocate<System.UInt16>()

		    while (local3 < local16.Length)

		        System.UInt16 item2 = .Item
		        item2.m_value = item2
		        local3 += 1
		    endwhile
            

		    Unity.Entities.BlobBuilderArray`1<System.Byte> blobBuilderArray3 = .Allocate<System.Byte>()

		    System.Byte item3 = .Item
		    item3.m_value = item3
		    local3 += 1
		endwhile
        
		item.NodeIndex = local15
		item.Type = local15
		item.ParentNode = local15
		local3 += 1
		endif
    

		Unity.Entities.BlobBuilderArray`1<ProjectM.Behaviours.BehaviourTreeNode_DebugData> blobBuilderArray4 = .Allocate<ProjectM.Behaviours.BehaviourTreeNode_DebugData>()
		System.Collections.Generic.List`1<ProjectM.Behaviours.BehaviourTreeBlobBuilder/NodeData> nodes3 = this.Nodes
		System.Int32 _size2 = nodes3._size

		if (local3 >= _size2)
        goto INSN_182694509
    endif
		ulong local31 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items2 = nodes3._items
		local3 += 1
		 local33 = _items2[local3]

		ProjectM.Behaviours.BehaviourTreeNode_DebugData item4 = .Item

		Unity.Entities.BlobBuilderArray`1<System.Int32> blobBuilderArray5 = .Allocate<System.Int32>()

		System.Int32 item5 = .Item
		item5.m_value = item5
		local3 += 1
		endwhile

		local3 += 1

		INSN_182694509:

		Unity.Entities.BlobAssetReference`1<ProjectM.Behaviours.BehaviourTreeBlob> blobAssetReference = .CreateBlobAssetReference<ProjectM.Behaviours.BehaviourTreeBlob>(4) //(Allocator allocator)

		.Dispose()

		if (local40 != 0)
    goto INSN_1826945AF
endif
		return blobAssetReference
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1826945AF:



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeBlobBuilder
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.Behaviours.BehaviourTreeBlobBuilder/NodeData> list = new System.Collections.Generic.List`1<ProjectM.Behaviours.BehaviourTreeBlobBuilder/NodeData>()

		list..ctor()
		this.Nodes = list

		base..ctor()
		return


