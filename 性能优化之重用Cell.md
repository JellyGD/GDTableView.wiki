# 重用Cell
tableview对Cell的重用提供了一个方法， `[tableView dequeueReusableCellWithIdentifier:Identifier];`，通过当前的方法来获取可重用的Cell，避免多次生成Cell以达到性能的优化。 

## 重用机制


