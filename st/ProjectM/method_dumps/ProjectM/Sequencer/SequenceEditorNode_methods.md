Type: SequenceEditorNode


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	System.Int32 get_CurrentVersion()
		System.Int32 CurrentVersion = this.<CurrentVersion>k__BackingField
		return CurrentVersion



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	System.Boolean get_IsInfinite()
		System.Boolean _IsInfinite = this._IsInfinite
		return _IsInfinite



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	System.Boolean get_IsExposed()
		System.Boolean _IsExposed = this._IsExposed
		return _IsExposed



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	System.String get_Guid()
		System.String _Guid = this._Guid
		return _Guid



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	System.Void set_Guid(System.String value)
		this._Guid = value



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	ProjectM.Sequencer.SequenceEditorNode_FlowNode get_Parent()
		ProjectM.Sequencer.SequenceEditorNode_FlowNode _Parent = this._Parent
		return _Parent



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	System.Void set_Parent(ProjectM.Sequencer.SequenceEditorNode_FlowNode value)
		this._Parent = value



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	System.String get_Name()
		System.String _Name = this._Name
		return _Name



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	System.Void set_Name(System.String value)
		this._Name = value



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	System.String get_ExposeIdentifier()
		System.String _ExposeIdentifier = this._ExposeIdentifier

		System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(_ExposeIdentifier) //(String value)

		if (isNullOrWhiteSpace != False)

		    System.Single duration = this.GetDuration()
		    return constant2
		endif
        
		System.String _ExposeIdentifier2 = this._ExposeIdentifier
		return _ExposeIdentifier2



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	System.Void set_ExposeIdentifier(System.String value)
		this._ExposeIdentifier = value



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	System.String get_RawExposeIdentifier()
		System.String _ExposeIdentifier = this._ExposeIdentifier
		return _ExposeIdentifier



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	System.Boolean get_Enabled()
		System.Boolean _Enabled = this._Enabled
		return _Enabled



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	System.Void set_Enabled(System.Boolean value)
		this._Enabled = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	ProjectM.Sequencer.SequenceEditorObject get_Sequence()
		ProjectM.Sequencer.SequenceEditorObject _Sequence = this._Sequence
		return _Sequence



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	System.Void set_Sequence(ProjectM.Sequencer.SequenceEditorObject value)
		this._Sequence = value



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	UnityEngine.UIElements.VisualElement get_VisualElement()
		UnityEngine.UIElements.VisualElement _VisualElement = this._VisualElement
		return _VisualElement



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	System.Void set_VisualElement(UnityEngine.UIElements.VisualElement value)
		this._VisualElement = value



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	System.Void add_OnDoRedraw(ProjectM.Sequencer.SequenceEditorNode/VoidDelegate value)
		ProjectM.Sequencer.SequenceEditorNode/VoidDelegate onDoRedraw = this.OnDoRedraw

		System.Delegate delegate = System.Delegate.Combine(onDoRedraw, value) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_184CBA943
            endif
		endif
        

		if (delegate == onDoRedraw)
		    return

		    INSN_184CBA943:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	System.Void remove_OnDoRedraw(ProjectM.Sequencer.SequenceEditorNode/VoidDelegate value)
		ProjectM.Sequencer.SequenceEditorNode/VoidDelegate onDoRedraw = this.OnDoRedraw

		System.Delegate delegate = System.Delegate.Remove(onDoRedraw, value) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_184CBABA3
            endif
		endif
        

		if (delegate == onDoRedraw)
		    return

		    INSN_184CBABA3:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	System.String get_ExtendedName()
		System.String _Name = this._Name
		return _Name



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	System.String get_IconClass()
		return "node-icon"



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	System.Boolean get_UseParallelParentDuration()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	System.Boolean IsUsingParallelParentDuration()

		System.Boolean useParallelParentDuration = this.UseParallelParentDuration

		if (useParallelParentDuration == False)
		    return useParallelParentDuration
		endif
        
		ProjectM.Sequencer.SequenceEditorNode_FlowNode _Parent = this._Parent
		System.Boolean local3 = _Parent._FlowType == constant5
		return local3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	System.Void Create(System.String name, System.Boolean enabled)
		this._Name = name
		System.String _Name = this._Name

		base.name = _Name
		this._Enabled = enabled
		ulong local5 = 0

		System.Guid guid = System.Guid.NewGuid()

		System.String string = .ToString()
		this._Guid = string

		this.OnCreate()

		System.Int32 currentVersion = this.CurrentVersion
		this._Version = currentVersion
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	System.Void InvokeOnDoRedraw()
		ProjectM.Sequencer.SequenceEditorNode/VoidDelegate onDoRedraw = this.OnDoRedraw

		if (onDoRedraw != 0)

		    onDoRedraw.Invoke()
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	System.Void CreateNewGuid()
		ulong local1 = 0

		System.Guid guid = System.Guid.NewGuid()

		System.String string = .ToString()
		this._Guid = string
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	System.Boolean IsInfiniteDuration()
		System.Boolean _IsInfinite = this._IsInfinite
		return _IsInfinite



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	ProjectM.Sequencer.NodeStatus GetNodeStatus()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	System.Single GetPreviewDuration()

		System.Boolean useParallelParentDuration = this.UseParallelParentDuration

		if (useParallelParentDuration != False)
		    ProjectM.Sequencer.SequenceEditorNode_FlowNode _Parent = this._Parent

		    if (_Parent._FlowType == constant5)

		        System.Single duration = _Parent.GetDuration()
		        return duration
		    endif
            

		    System.Single duration2 = this.GetDuration()
		    return duration2
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	System.Void OnCreate()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	System.Boolean get_HasParent()
		ProjectM.Sequencer.SequenceEditorNode_FlowNode _Parent = this._Parent
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_Parent, local3) //(Object x, Object y)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	System.Boolean get_EnabledInTree()

		if (this._Enabled == False)
		    ulong local1 = 0
		    return local1
		endif
        
		ProjectM.Sequencer.SequenceEditorNode_FlowNode _Parent = this._Parent
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_Parent, local4) //(Object x, Object y)

		if (boolean == False)
            goto INSN_184CBA9C8
        endif
		return True

		INSN_184CBA9C8:
		ProjectM.Sequencer.SequenceEditorNode_FlowNode _Parent2 = this._Parent

		System.Boolean enabledInTree = _Parent2.EnabledInTree
		return enabledInTree
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	System.Int32 get_Level()
		ulong local2 = 0

		System.Int32 level = this.GetLevel(local2) //(Int32 level)
		return level



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	System.Int32 GetLevel(System.Int32 level)
		ProjectM.Sequencer.SequenceEditorNode_FlowNode _Parent = this._Parent
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_Parent, local4) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.Sequencer.SequenceEditorNode_FlowNode _Parent2 = this._Parent
		    System.Int32 local7 = level + 1

		    System.Int32 level = _Parent2.GetLevel(local7) //(Int32 level)
		    return level
		endif
        
		return level
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	System.Boolean RemoveFromHierarchy()
		ProjectM.Sequencer.SequenceEditorNode_FlowNode _Parent = this._Parent
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_Parent, local3) //(Object x, Object y)

		if (boolean == False)
		    return boolean
		endif
        
		ProjectM.Sequencer.SequenceEditorNode_FlowNode _Parent2 = this._Parent
		ulong local7 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(this, local7) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_184CB994D
        endif
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> _ChildNodes = _Parent2._ChildNodes

		if (_ChildNodes == 0)
            goto INSN_184CB994D
        endif

		System.Boolean boolean3 = _ChildNodes.Remove(this) //(T item)

		if (boolean3 == False)
            goto INSN_184CB994D
        endif
		this._Parent = 0
		return boolean3

		INSN_184CB994D:
		ulong local12 = 0
		return local12
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	System.Void OnVersionChanged(System.Int32 previousVersion, System.Int32 newVersion)



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	System.Void ValidateVersion()
		System.Int32 _Version = this._Version

		System.Int32 currentVersion = this.CurrentVersion

		if (_Version != currentVersion)
		    System.Int32 _Version2 = this._Version

		    System.Int32 currentVersion2 = this.CurrentVersion

		    this.OnVersionChanged(_Version2, currentVersion2) //(Int32 previousVersion, Int32 newVersion)

		    System.Int32 currentVersion3 = this.CurrentVersion
		    this._Version = currentVersion3
		    ulong local7 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(this, local7) //(Object x, Object y)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	System.Boolean IsSelfOrDecendantOf(ProjectM.Sequencer.SequenceEditorNode node)

		System.Boolean boolean = UnityEngine.Object.op_Equality(this, node) //(Object x, Object y)

		if (boolean != False)
		    return True
		endif
        
		ProjectM.Sequencer.SequenceEditorNode_FlowNode _Parent = this._Parent
		ulong local6 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(_Parent, local6) //(Object x, Object y)

		if (boolean2 != False)
            goto INSN_184CB8FE4
        endif
		ProjectM.Sequencer.SequenceEditorNode_FlowNode _Parent2 = this._Parent
		System.Int32 1 = 1

		System.Boolean boolean3 = _Parent2._IsDecendantOf(node, 1) //(SequenceEditorNode node, Int32 level)
		return boolean3

		INSN_184CB8FE4:
		ulong local11 = 0
		return local11
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	System.Boolean IsDecendantOf(ProjectM.Sequencer.SequenceEditorNode node)
		ProjectM.Sequencer.SequenceEditorNode_FlowNode _Parent = this._Parent
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_Parent, local4) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.Sequencer.SequenceEditorNode_FlowNode _Parent2 = this._Parent
		    System.Int32 1 = 1

		    System.Boolean boolean2 = _Parent2._IsDecendantOf(node, 1) //(SequenceEditorNode node, Int32 level)
		    return boolean2
		endif
        
		ulong local9 = 0
		return local9
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	System.Boolean _IsDecendantOf(ProjectM.Sequencer.SequenceEditorNode node, System.Int32 level)

		if (level > 0)

		    System.Boolean boolean = UnityEngine.Object.op_Equality(node, this) //(Object x, Object y)

		    if (boolean != False)
		        return True
		    endif
            
		    ProjectM.Sequencer.SequenceEditorNode_FlowNode _Parent = this._Parent
		    ulong local7 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(_Parent, local7) //(Object x, Object y)

		    if (boolean2 != False)
                goto INSN_184CBA88E
            endif
		    ProjectM.Sequencer.SequenceEditorNode_FlowNode _Parent2 = this._Parent
		    System.Int32 local10 = level + 1

		    System.Boolean boolean3 = _Parent2._IsDecendantOf(node, local10) //(SequenceEditorNode node, Int32 level)
		    return boolean3

		    INSN_184CBA88E:
		    ulong local13 = 0
		    return local13
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	System.String GetPathString()
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor()

		this.InternalGetPathString(list) //(List`1 path)

		System.String string = System.String.Join("/", list) //(String separator, IEnumerable`1 values)
		return string



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	System.Void InternalGetPathString(System.Collections.Generic.List`1<System.String> path)

		System.Boolean boolean = UnityEngine.Object.op_Inequality()

		if (boolean != False)

		    System.String extendedName = this.ExtendedName
		else
		    System.String _Name = this._Name
		endif
        
		ulong local7 = 0

		path.Insert(local7, _Name) //(Int32 index, T item)
		ulong local9 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(this, local9) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_184CB8E0F
        endif
		endwhile
    
		goto INSN_184CB8D68
    
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode
	System.Void .ctor()
		this._ExposeIdentifier = ""

		base..ctor()
		return


