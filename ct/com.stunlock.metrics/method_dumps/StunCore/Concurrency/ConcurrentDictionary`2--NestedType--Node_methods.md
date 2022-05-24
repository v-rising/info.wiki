Type: Node


	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2/Node
	System.Void .ctor(TKey key, TValue value, System.Int32 hashcode, StunCore.Concurrency.ConcurrentDictionary`2/Node<TKey,TValue> next)

		base..ctor()
		this.m_value = value
		this.m_key = key
		this.m_next = 0
		this.m_hashcode = hashcode
		return
		throw new System.NullReferenceException()


