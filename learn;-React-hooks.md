## 問題回顧：《教程：井字棋游戏》
> `onSquareClick={handleClick(0)} `中為什麼`value={squares[0]}`的寫法會導致handleClick被反复無限調用，而`onSquareClick={() => handleClick(0)}`不會
 結果：原因是`() => handleClick(0)`不會在組件渲染時執行handleClick函數，而直接調用handleClick(0)則會在重新渲染組件的時候被調用。而handleClick函數中存在重新渲染組件的 
 操作：即改變組件狀態後會重新渲染組件。這回導致點擊後會不斷的發生【重新渲染】->【handleClick執行】->【重新渲染】->.....
> 