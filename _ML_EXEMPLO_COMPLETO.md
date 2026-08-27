`# ==========================================
# MACHINE LEARNING - EXEMPLO COMPLETO
# ==========================================

# 1. Importar bibliotecas
import pandas as pd

from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score


# ==========================================
# 2. CRIAR OS DADOS
# ==========================================

dados = {
    "idade": [22, 35, 41, 28, 52, 31, 45, 26, 38, 50],
    "renda": [1800, 4200, 5500, 2500, 7000, 3200, 6000, 2100, 4500, 6800],
    "compras_mensais": [2, 8, 10, 3, 12, 5, 9, 2, 7, 11],
    "tempo_cliente": [5, 24, 36, 8, 48, 18, 30, 6, 26, 42],
    "comprou": [0, 1, 1, 0, 1, 1, 1, 0, 1, 1]
}

df = pd.DataFrame(dados)


# ==========================================
# 3. SEPARAR FEATURES (X) E TARGET (y)
# ==========================================

X = df[["idade", "renda", "compras_mensais", "tempo_cliente"]]

y = df["comprou"]


# ==========================================
# 4. SEPARAR TREINO E TESTE
# ==========================================

X_train, X_test, y_train, y_test = train_test_split(
    X,
    y,
    test_size=0.2,
    random_state=42
)


# ==========================================
# 5. PADRONIZAR OS DADOS
# ==========================================

scaler = StandardScaler()

X_train_scaled = scaler.fit_transform(X_train)

X_test_scaled = scaler.transform(X_test)


# ==========================================
# 6. CRIAR O MODELO
# ==========================================

modelo = LogisticRegression()


# ==========================================
# 7. TREINAR O MODELO
# ==========================================

modelo.fit(X_train_scaled, y_train)


# ==========================================
# 8. FAZER PREVISÕES
# ==========================================

previsoes = modelo.predict(X_test_scaled)


# ==========================================
# 9. AVALIAR O MODELO
# ==========================================

acuracia = accuracy_score(y_test, previsoes)


# ==========================================
# 10. MOSTRAR OS RESULTADOS
# ==========================================

print("Valores reais: ", y_test.values)

print("Previsões:     ", previsoes)

print(f"Acurácia: {acuracia * 100:.2f}%")`