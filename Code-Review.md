1. Вместо использования `Spacer().frame(height: 15)` лучше использовать VStack с Spacing или `.padding(EdgeInsets(top: 10, leading: 5, bottom: 10, trailing: 5))` и задавать любые значения. `.padding(.bottom, 100)` - отступ снизу в 100 пикселей.

2. 