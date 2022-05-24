Type: HybridLineRendererComponent


	Generated Pseudocode:

	Declaring Type: HybridLineRendererComponent
	UnityEngine.LineRenderer get_LineRenderer()
		UnityEngine.LineRenderer _LineRenderer = this._LineRenderer
		return _LineRenderer



	Generated Pseudocode:

	Declaring Type: HybridLineRendererComponent
	System.Void set_LineRenderer(UnityEngine.LineRenderer value)
		this._LineRenderer = value



	Generated Pseudocode:

	Declaring Type: HybridLineRendererComponent
	System.Void Awake()

		UnityEngine.LineRenderer component = base.GetComponent<UnityEngine.LineRenderer>()
		this._LineRenderer = component



	Generated Pseudocode:

	Declaring Type: HybridLineRendererComponent
	System.Void CalculateThrowArc()
		System.Collections.Generic.List`1<UnityEngine.Vector3> positions = this.Positions
		System.Int32 throwCurveNodes = this.ThrowCurveNodes
		UnityEngine.LineRenderer _LineRenderer = this._LineRenderer

		System.Int32 positionCount = _LineRenderer.positionCount

		if (positionCount != throwCurveNodes)
		    UnityEngine.LineRenderer _LineRenderer2 = this._LineRenderer

		    _LineRenderer2.positionCount = throwCurveNodes
		endif
        
		System.Collections.Generic.List`1<UnityEngine.Vector3> positions2 = this.Positions

		if ( > 0)
            goto INSN_18487E880
        endif
		ulong local9 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_18487E880:
		T[] _items = positions2._items
		T local12 = _items[1]

		[instruction error - managed method being called is null]
		System.Collections.Generic.List`1<UnityEngine.Vector3> positions3 = this.Positions
		  = .

		if ( > 2)
            goto INSN_18487E8D3
        endif
		ulong local14 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_18487E8D3:
		T[] _items2 = positions3._items
		T local17 = _items2[4]

		[instruction error - managed method being called is null]
		System.Collections.Generic.List`1<UnityEngine.Vector3> positions4 = this.Positions
		System.Int64 local19 = 1
		UnityEngine.LineRenderer _LineRenderer3 = this._LineRenderer
		  = .

		if ( > 0)
            goto INSN_18487E930
        endif
		ulong local21 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_18487E930:
		T[] _items3 = positions4._items
		T local23 = _items3[1]

		_LineRenderer3.SetPosition()
		System.Int32 throwCurveNodes2 = this.ThrowCurveNodes
		ulong local27 = 0

		if (throwCurveNodes2 <= 0)
            goto INSN_18487EB06
        endif
		System.Collections.Generic.List`1<UnityEngine.Vector3> positions5 = this.Positions

		if ( > 1)
            goto INSN_18487E9BD
        endif
		ulong local29 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		System.Int32 throwCurveNodes3 = this.ThrowCurveNodes

		INSN_18487E9BD:
		local27 += 1
		System.Int32 local32 = throwCurveNodes3 + 1
		UnityEngine.LineRenderer _LineRenderer4 = this._LineRenderer
		local19 += 1

		[instruction error - managed method being called is null]
		  = .

		_LineRenderer4.SetPosition()
		System.Int32 throwCurveNodes4 = this.ThrowCurveNodes

		INSN_18487EB06:
		UnityEngine.LineRenderer _LineRenderer5 = this._LineRenderer
		System.Collections.Generic.List`1<UnityEngine.Vector3> positions6 = this.Positions

		if ( > 2)
            goto INSN_18487EB24
        endif
		ulong local40 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_18487EB24:
		T[] _items4 = positions6._items
		T local42 = _items4[4]

		_LineRenderer5.SetPosition()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: HybridLineRendererComponent
	System.Void CalculateStandard()
		System.Collections.Generic.List`1<UnityEngine.Vector3> positions = this.Positions
		UnityEngine.LineRenderer _LineRenderer = this._LineRenderer
		System.Int32 _size = positions._size

		System.Int32 positionCount = _LineRenderer.positionCount

		if (positionCount != _size)
		    UnityEngine.LineRenderer _LineRenderer2 = this._LineRenderer

		    _LineRenderer2.positionCount = _size
		endif
        
		System.Collections.Generic.List`1<UnityEngine.Vector3> positions2 = this.Positions
		ulong local9 = 0

		while (local9 < )
		    UnityEngine.LineRenderer _LineRenderer3 = this._LineRenderer
		    local9 += 1
		    ulong local11 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = positions2._items

		    _LineRenderer3.SetPosition()
		    System.Collections.Generic.List`1<UnityEngine.Vector3> positions3 = this.Positions
		    local9 += 1
		    local9 += 12
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: HybridLineRendererComponent
	System.Void Reset()

		UnityEngine.LineRenderer component = base.GetComponent<UnityEngine.LineRenderer>()
		this._LineRenderer = component



	Generated Pseudocode:

	Declaring Type: HybridLineRendererComponent
	System.Void SetPosition(System.Int32 positionIndex, Unity.Mathematics.float3 float3Value)
		System.Single single = float3Value.z
		System.Collections.Generic.List`1<UnityEngine.Vector3> positions = this.Positions

		[instruction error - managed method being called is null]
		  = single.

		positions.set_Item()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: HybridLineRendererComponent
	System.Void Refresh()
		UnityEngine.LineRenderer _LineRenderer = this._LineRenderer
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_LineRenderer, local3) //(Object x, Object y)

		if (boolean == False)

		    if (this.ThrowCurve == boolean)
		        System.Collections.Generic.List`1<UnityEngine.Vector3> positions = this.Positions
		        UnityEngine.LineRenderer _LineRenderer2 = this._LineRenderer
		        System.Int32 _size = positions._size

		        System.Int32 positionCount = _LineRenderer2.positionCount

		        if (positionCount != _size)
		            UnityEngine.LineRenderer _LineRenderer3 = this._LineRenderer

		            _LineRenderer3.positionCount = _size
		        endif
                
		        System.Collections.Generic.List`1<UnityEngine.Vector3> positions2 = this.Positions
		        ulong local13 = 0

		        while (local13 < )
		            UnityEngine.LineRenderer _LineRenderer4 = this._LineRenderer
		            local13 += 1
		            ulong local15 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items = positions2._items

		            _LineRenderer4.SetPosition()
		            System.Collections.Generic.List`1<UnityEngine.Vector3> positions3 = this.Positions
		            local13 += 1
		            local13 += 12
		        endwhile
                
		        goto INSN_18487ED5E
                

		        this.CalculateThrowArc()
		        return

		        INSN_18487ED5E:
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: HybridLineRendererComponent
	System.Void .ctor()
		System.Collections.Generic.List`1<UnityEngine.Vector3> list = new System.Collections.Generic.List`1<UnityEngine.Vector3>()

		list..ctor()
		this.Positions = list

		base..ctor()
		return


