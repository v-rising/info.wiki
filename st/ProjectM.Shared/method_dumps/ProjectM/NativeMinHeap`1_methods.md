Type: NativeMinHeap`1


	Generated Pseudocode:

	Declaring Type: ProjectM.NativeMinHeap`1
	System.Int32 get_Capacity()
		System.Int32 Capacity = this.<Capacity>k__BackingField
		return Capacity



	Generated Pseudocode:

	Declaring Type: ProjectM.NativeMinHeap`1
	System.Void set_Capacity(System.Int32 value)
		this.<Capacity>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.NativeMinHeap`1
	System.Int32 get_Length()

		T t = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef()
		return constant15



	Generated Pseudocode:

	Declaring Type: ProjectM.NativeMinHeap`1
	System.Void .ctor(System.Int32 capacity, Unity.Collections.Allocator allocator)
		System.Int32 local3 = allocator.value__

		if (local3 > 1)

		    System.Int32 int32 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf()

		    System.Int32 int322 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AlignOf()

		    System.Void* void* = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.Malloc()
		    this._TreeData = void*
		    this._AllocatorLabel = local3

		    T t = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef(void*) //(Void* ptr)
		    ulong local9 = 0
		    t. = local9
		    t. = local9
		    ulong local10 = 0
		    this.<Capacity>k__BackingField = capacity

		    ..ctor()
		    ulong local13 = 0
		    this._Heap = local10

		    ..ctor()
		    ulong local16 = 0
		    this._Elements = local13

		    ..ctor()
		    this._FreeIndices = local16
		    return
		endif
        
		System.ArgumentException argumentException = new System.ArgumentException()

		argumentException..ctor("Allocator must be Temp, TempJob or Persistent", "allocator") //(String message, String paramName)



	Generated Pseudocode:

	Declaring Type: ProjectM.NativeMinHeap`1
	System.Boolean TryPopNewDataIndex(ProjectM.NativeMinHeap`1/TreeData<T>& treeData, System.Int32& index)
		  = treeData.

		if ( != 0)
		    index.m_value = this
		    return True
		endif
        
		  = treeData.

		if ( == null)
            goto INSN_184777E62
        endif
		  = treeData.
		index.m_value = 
		return True

		INSN_184777E62:
		ulong local4 = 0
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.NativeMinHeap`1
	System.Void PushFreeDataIndex(ProjectM.NativeMinHeap`1/TreeData<T>& treeData, System.Int32 index)
		  = treeData.
		Unity.Collections.NativeArray`1<System.Int32> _FreeIndices = this._FreeIndices
		_FreeIndices.m_Buffer = index
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.NativeMinHeap`1
	System.Void Dispose()
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()
		Unity.Collections.Allocator _AllocatorLabel = this._AllocatorLabel

		System.Boolean isValidAllocator = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.IsValidAllocator(_AllocatorLabel) //(Allocator allocator)

		if (isValidAllocator != False)

		    Unity.Collections.LowLevel.Unsafe.UnsafeUtility.Free()
		    return
		endif
        
		System.InvalidOperationException invalidOperationException = new System.InvalidOperationException()

		invalidOperationException..ctor("The NativeArray can not be Disposed because it was not allocated with a valid allocator.") //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.NativeMinHeap`1
	T Pop()

		if ( == 1)
		endif
        

		if ( != 1)
            goto INSN_1847778B1
        endif

		INSN_1847778B1:

		if ( == 0)
            goto INSN_184777968
        endif
		il2cppMethodInfo += il2cppMethodInfo
		//UNKNOWN CLASS OFFSET READ HERE

		if ("{il2cpp array field il2cppMethodInfo->}" != 1)
            goto INSN_184777958
        endif

		INSN_184777958:

		INSN_184777968:
		ulong local2 = 0
		this._TreeData = local2
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.NativeMinHeap`1
	System.Void HeapifyTopToBottom(System.Int32 sizeOfTree, System.Int32 index)
		Unity.Collections.NativeArray`1<ProjectM.NativeMinHeap`1/Element<T>> _Heap = this._Heap

		if (sizeOfTree != )
		    index += index
		    ulong local4 = 0
		    if (local4 == 0) index = sizeOfTree

		    if (sizeOfTree > )
		        _Heap.m_Buffer = local4
		        Unity.Collections.NativeArray`1<ProjectM.NativeMinHeap`1/Element<T>> _Heap2 = this._Heap
		        _Heap2.m_Buffer = sizeOfTree
		    endif
            
		    index += index

		    if (sizeOfTree < )
		    else
		        sizeOfTree = index

		        if (constant7 > )
		            _Heap.m_Buffer = il2cppMethodInfo
		            Unity.Collections.NativeArray`1<ProjectM.NativeMinHeap`1/Element<T>> _Heap3 = this._Heap
		            _Heap3.m_Buffer = 
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.NativeMinHeap`1
	System.Void Push(T value, System.Single weight)

		T t = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef()
		  = .

		if (constant10 != 0)
		    t. = t
		else
		      = .

		    if (constant12 != )
		          = .
		        t. = t
		    else
		        ulong local6 = 0
		        System.Int64 local7 = 0xFFFFFFFF
		    endif
            

		    if (local6 == 0)
                goto INSN_184777C3B
            endif
		endif
        
		Unity.Collections.NativeArray`1<T> _Elements = this._Elements
		weight += weight
		_Elements.m_Buffer = constant21
		Unity.Collections.NativeArray`1<ProjectM.NativeMinHeap`1/Element<T>> _Heap = this._Heap
		_Heap.m_Length = weight

		INSN_184777C3B:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.NativeMinHeap`1
	System.Void HeapifyBottomToTop(System.Int32 index)

		if (index > 1)
		    index -= index
		    Unity.Collections.NativeArray`1<ProjectM.NativeMinHeap`1/Element<T>> _Heap = this._Heap

		    if (constant2 > )
		        _Heap.m_Buffer = 
		        Unity.Collections.NativeArray`1<ProjectM.NativeMinHeap`1/Element<T>> _Heap2 = this._Heap
		        _Heap2.m_Buffer = index
		    endif
            
		endif
        
		return


