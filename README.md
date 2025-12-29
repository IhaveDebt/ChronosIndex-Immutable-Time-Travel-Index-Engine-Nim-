# ChronosIndex
# Persistent Time-Travel Index Engine
# Nim 2.x

import tables, hashes, sequtils, strutils

type
  Version = int
  Key = string
  Value = string

  Node = ref object
    data: Table[Key, Value]
    parent: Node
    version: Version

  Index = ref object
    head: Node
    currentVersion: Version

# =========================
# Initialization
# =========================

proc newIndex(): Index =
  let root = Node(
    data: initTable[Key, Value](),
    parent: nil,
    version: 0
  )
  Index(head: root, currentVersion: 0)

# =========================
# Versioned Write
# =========================

proc put(idx: Index, k: Key, v: Value): Version =
  var newData = idx.head.data
  newData[k] = v

  let newNode = Node(
    data: newData,
    parent: idx.head,
    version: idx.currentVersion + 1
  )

  idx.head = newNode
  idx.currentVersion += 1
  idx.currentVersion

# =========================
# Time-Travel Read
# =========================

proc getAt(idx: Index, k: Key, ver: Version): Option[Value] =
  var cursor = idx.head
  while cursor != nil:
    if cursor.version <= ver and cursor.data.hasKey(k):
      return some(cursor.data[k])
    cursor = cursor.parent
  return none(Value)

# =========================
# Snapshot Integrity
# =========================

proc snapshotHash(node: Node): Hash =
  var h: Hash = 0
  for k, v in node.data.pairs:
    h = h !& hash(k & v)
  result = h

# =========================
# Audit Trail
# =========================

proc audit(idx: Index) =
  var cursor = idx.head
  echo "Audit Trail:"
  while cursor != nil:
    echo "Version ", cursor.version,
         " | Hash ", snapshotHash(cursor)
    cursor = cursor.parent

# =========================
# Demo
# =========================

when isMainModule:
  let idx = newIndex()

  discard idx.put("user:1", "Alice")
  discard idx.put("user:2", "Bob")
  discard idx.put("user:1", "Alice_v2")

  echo idx.getAt("user:1", 1).get("N/A")
  echo idx.getAt("user:1", 2).get("N/A")

  idx.audit()
