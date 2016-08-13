Links
### [JDL Studio](https://jhipster.github.io/jdl-studio/#/view/enum%20NodeStatus%20%7B%20DISABLED,%20STOPPED,%20WAITING,%20RUNNING%20%7D%0Aenum%20WorkerStatus%20%7B%20STOPPED,%20RUNNING%20%7D%0Aenum%20ActionStatus%20%7B%20PENDING,%20COMPLETED,%20ERROR%20%7D%0Aenum%20Actions%20%7B%20KILL,%20START_WORKER,%20STOP_WORKER%20%7D%0Aenum%20ConfigurationKeys%20%7B%20VERSION,%20MAX_WORKERS%20%7D%0A%0Aentity%20Node%20%7B%0A%20%20name%20String%20required,%0A%20%20key%20String%20required,%0A%20%20status%20NodeStatus,%0A%20%20date%20ZonedDateTime,%0A%7D%0A%0Aentity%20NodeInfo%20%7B%0A%20%20hostname%20String,%0A%20%20ip%20String,%0A%20%20os%20String,%0A%7D%0A%0Aentity%20Worker%20%7B%0A%20%20command%20String%20required,%0A%20%20args%20String,%0A%20%20status%20WorkerStatus,%0A%7D%0A%0Aentity%20Config%20%7B%0A%20%20key%20ConfigurationKeys%20required,%0A%20%20value%20String%20required,%0A%7D%0A%0Aentity%20Output%20%7B%0A%20%20message%20String%20required,%0A%7D%0A%0Aentity%20Action%20%7B%0A%20%20action%20Actions%20required,%0A%20%20args%20String,%0A%20%20status%20ActionStatus,%0A%20%20date%20ZonedDateTime,%0A%7D%0A%0Arelationship%20OneToOne%20%7B%20Node%7Binfo%7D%20to%20NodeInfo%7Bnode%7D%20%7D%0Arelationship%20OneToMany%20%7B%20Node%7Bworker%7D%20to%20Worker%7Bnode(name)%7D%20%7D%0Arelationship%20OneToMany%20%7B%20Node%7Baction(name)%7D%20to%20Action%7Bnode(name)%7D%20%7D%0Arelationship%20OneToMany%20%7B%20Node%7Boutput(message)%7D%20to%20Output%7Bnode(name)%7D%20%7D%0Arelationship%20OneToMany%20%7B%20Node%7Bconfig(key)%7D%20to%20Config%7Bnode(name)%7D%20%7D%0A%0Arelationship%20OneToMany%20%7B%20Worker%7Boutput(message)%7D%20to%20Output%7Bworker%7D%20%7D%0A%0Apaginate%20Config,%20Worker,%20Node%20with%20pagination%0Aservice%20Config,%20Worker,%20Node%20with%20serviceClass)

Data Model
```  `
enum NodeStatus { DISABLED, STOPPED, WAITING, RUNNING }
enum WorkerStatus { STOPPED, RUNNING }
enum ActionStatus { PENDING, COMPLETED, ERROR }
enum Actions { KILL, START_WORKER, STOP_WORKER }
enum ConfigurationKeys { VERSION, MAX_WORKERS }

entity Node {
  name String required,
  secret String required,
  status NodeStatus,
  date ZonedDateTime,
  hostname String,
  ip String,
  os String,
}

entity Worker {
  status WorkerStatus,
}

entity Command {
  description String,
  command String,
  args String,
}

entity Config {
  key ConfigurationKeys required,
  value String required,
}

entity Output {
  message String required,
}

entity Action {
  action Actions required,
  args String,
  status ActionStatus,
  date ZonedDateTime,
}

relationship OneToMany { Node{worker} to Worker{node(name)} }
relationship OneToMany { Node{action(name)} to Action{node(name)} }
relationship OneToMany { Node{output(message)} to Output{node(name)} }
relationship OneToMany { Node{config(key)} to Config{node(name)} }

relationship OneToMany { Worker{output(message)} to Output{worker} }
relationship OneToOne { Worker{command(description)} to Command{worker} }

paginate Config, Worker, Output, Node with pagination
service Config, Worker, Output, Node with serviceClass