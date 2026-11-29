
import React, { useCallback, useState } from 'react';
import {
  Alert,
  FlatList,
  KeyboardAvoidingView,
  Platform,
  SafeAreaView,
  ScrollView,
  StatusBar,
  StyleSheet,
  Text,
  TextInput,
  TouchableOpacity,
  View,
} from 'react-native';

import { NavigationContainer, useFocusEffect } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import { SQLiteProvider, useSQLiteContext } from 'expo-sqlite';

const Stack = createNativeStackNavigator();

// Inicialização do banco de dados
async function initializeDatabase(db) {
  await db.execAsync(`
    CREATE TABLE IF NOT EXISTS expenses (
      id INTEGER PRIMARY KEY AUTOINCREMENT,
      description TEXT NOT NULL,
      amount REAL NOT NULL,
      category TEXT NOT NULL,
      created_at TEXT NOT NULL
    );
  `);
}

// Formatação de valores em reais
function money(value) {
  return Number(value || 0).toLocaleString('pt-BR', {
    style: 'currency',
    currency: 'BRL',
  });
}

// TELA INICIAL
function HomeScreen({ navigation }) {
  const db = useSQLiteContext();
  const [expenses, setExpenses] = useState([]);

  const loadExpenses = useCallback(async () => {
    try {
      const rows = await db.getAllAsync(
        'SELECT * FROM expenses ORDER BY id DESC'
      );
      setExpenses(rows);
    } catch (error) {
      Alert.alert('Erro', 'Não foi possível carregar as despesas.');
    }
  }, [db]);

  useFocusEffect(
    useCallback(() => {
      loadExpenses();
    }, [loadExpenses])
  );

  const total = expenses.reduce(
    (sum, item) => sum + Number(item.amount),
    0
  );

  function confirmDelete(id) {
    Alert.alert(
      'Excluir despesa',
      'Deseja realmente excluir este registro?',
      [
        { text: 'Cancelar', style: 'cancel' },
        {
          text: 'Excluir',
          style: 'destructive',
          onPress: async () => {
            try {
              await db.runAsync(
                'DELETE FROM expenses WHERE id = ?',
                id
              );
              loadExpenses();
            } catch (error) {
              Alert.alert('Erro', 'Não foi possível excluir a despesa.');
            }
          },
        },
      ]
    );
  }

  return (
    <SafeAreaView style={styles.safe}>
      <StatusBar barStyle="light-content" backgroundColor="#101827" />

      <ScrollView contentContainerStyle={styles.container}>
        <Text style={styles.eyebrow}>ORGANIZAÇÃO FINANCEIRA</Text>

        <Text style={styles.title}>Meu Controle</Text>

        <Text style={styles.subtitle}>
          Acompanhe suas despesas em um só lugar.
        </Text>

        <View style={styles.balanceCard}>
          <Text style={styles.balanceLabel}>
            Total de despesas registradas
          </Text>

          <Text style={styles.balanceValue}>
            {money(total)}
          </Text>

          <Text style={styles.balanceFoot}>
            {expenses.length} lançamento(s)
          </Text>
        </View>

        <TouchableOpacity
          style={styles.primaryButton}
          onPress={() => navigation.navigate('NovaDespesa')}
        >
          <Text style={styles.primaryButtonText}>
            ＋ Adicionar despesa
          </Text>
        </TouchableOpacity>

        <View style={styles.sectionHeader}>
          <Text style={styles.sectionTitle}>
            Últimas despesas
          </Text>

          <Text style={styles.counter}>
            {expenses.length} registros
          </Text>
        </View>

        {expenses.length === 0 ? (
          <View style={styles.emptyBox}>
            <Text style={styles.emptyTitle}>
              Nenhuma despesa cadastrada
            </Text>

            <Text style={styles.emptyText}>
              Toque em "Adicionar despesa" para fazer seu primeiro lançamento.
            </Text>
          </View>
        ) : (
          <FlatList
            data={expenses}
            keyExtractor={(item) => String(item.id)}
            scrollEnabled={false}
            renderItem={({ item }) => (
              <View style={styles.expenseRow}>
                <View style={styles.expenseInfo}>
                  <Text style={styles.expenseName}>
                    {item.description}
                  </Text>

                  <Text style={styles.expenseMeta}>
                    {item.category} • {item.created_at}
                  </Text>
                </View>

                <View style={styles.expenseRight}>
                  <Text style={styles.expenseAmount}>
                    {money(item.amount)}
                  </Text>

                  <TouchableOpacity
                    onPress={() => confirmDelete(item.id)}
                  >
                    <Text style={styles.deleteText}>
                      Excluir
                    </Text>
                  </TouchableOpacity>
                </View>
              </View>
            )}
          />
        )}

        <Text style={styles.footer}>
          Dados salvos localmente no SQLite.
        </Text>
      </ScrollView>
    </SafeAreaView>
  );
}

// TELA DE CADASTRO
function AddExpenseScreen({ navigation }) {
  const db = useSQLiteContext();

  const [description, setDescription] = useState('');
  const [amount, setAmount] = useState('');
  const [category, setCategory] = useState('Alimentação');

  const categories = [
    'Alimentação',
    'Transporte',
    'Estudos',
    'Lazer',
    'Outros',
  ];

  async function saveExpense() {
    const cleanDescription = description.trim();
    const numericAmount = Number(amount.replace(',', '.'));

    if (!cleanDescription) {
      Alert.alert('Atenção', 'Informe a descrição da despesa.');
      return;
    }

    if (
      !amount.trim() ||
      !Number.isFinite(numericAmount) ||
      numericAmount <= 0
    ) {
      Alert.alert('Atenção', 'Informe um valor válido maior que zero.');
      return;
    }

    const date = new Date().toLocaleDateString('pt-BR');

    try {
      await db.runAsync(
        `INSERT INTO expenses
        (description, amount, category, created_at)
        VALUES (?, ?, ?, ?)`,
        cleanDescription,
        numericAmount,
        category,
        date
      );

      Alert.alert(
        'Sucesso',
        'Despesa cadastrada com sucesso!',
        [
          {
            text: 'OK',
            onPress: () => navigation.navigate('Início'),
          },
        ]
      );
    } catch (error) {
      Alert.alert('Erro', 'Não foi possível salvar a despesa.');
    }
  }

  return (
    <SafeAreaView style={styles.safe}>
      <KeyboardAvoidingView
        style={{ flex: 1 }}
        behavior={Platform.OS === 'ios' ? 'padding' : undefined}
      >
        <ScrollView contentContainerStyle={styles.container}>
          <TouchableOpacity onPress={() => navigation.goBack()}>
            <Text style={styles.backText}>‹ Voltar</Text>
          </TouchableOpacity>

          <Text style={styles.title}>Nova despesa</Text>

          <Text style={styles.subtitle}>
            Preencha os dados do lançamento.
          </Text>

          <View style={styles.formCard}>
            <Text style={styles.label}>Descrição</Text>

            <TextInput
              style={styles.input}
              placeholder="Ex.: Compra no supermercado"
              placeholderTextColor="#8490A3"
              value={description}
              onChangeText={setDescription}
              maxLength={80}
            />

            <Text style={styles.label}>Valor (R$)</Text>

            <TextInput
              style={styles.input}
              placeholder="Ex.: 35,90"
              placeholderTextColor="#8490A3"
              value={amount}
              onChangeText={setAmount}
              keyboardType="decimal-pad"
            />

            <Text style={styles.label}>Categoria</Text>

            <View style={styles.categoryWrap}>
              {categories.map((item) => (
                <TouchableOpacity
                  key={item}
                  style={[
                    styles.categoryChip,
                    category === item && styles.categoryChipActive,
                  ]}
                  onPress={() => setCategory(item)}
                >
                  <Text
                    style={[
                      styles.categoryText,
                      category === item && styles.categoryTextActive,
                    ]}
                  >
                    {item}
                  </Text>
                </TouchableOpacity>
              ))}
            </View>

            <TouchableOpacity
              style={styles.primaryButton}
              onPress={saveExpense}
            >
              <Text style={styles.primaryButtonText}>
                Salvar despesa
              </Text>
            </TouchableOpacity>
          </View>

          <Text style={styles.footer}>
            Ao salvar, o registro será armazenado no banco de dados SQLite do aparelho.
          </Text>
        </ScrollView>
      </KeyboardAvoidingView>
    </SafeAreaView>
  );
}

// NAVEGAÇÃO ENTRE AS TELAS
function AppNavigation() {
  return (
    <NavigationContainer>
      <Stack.Navigator
        initialRouteName="Início"
        screenOptions={{
          headerStyle: { backgroundColor: '#101827' },
          headerTintColor: '#FFFFFF',
          headerTitleStyle: { fontWeight: '700' },
          contentStyle: { backgroundColor: '#101827' },
        }}
      >
        <Stack.Screen
          name="Início"
          component={HomeScreen}
          options={{ title: 'Meu Controle' }}
        />

        <Stack.Screen
          name="NovaDespesa"
          component={AddExpenseScreen}
          options={{ title: 'Cadastrar despesa' }}
        />
      </Stack.Navigator>
    </NavigationContainer>
  );
}

// APLICAÇÃO PRINCIPAL
export default function App() {
  return (
    <SQLiteProvider
      databaseName="controle_financeiro.db"
      onInit={initializeDatabase}
    >
      <AppNavigation />
    </SQLiteProvider>
  );
}

// ESTILIZAÇÃO
const styles = StyleSheet.create({
  safe: {
    flex: 1,
    backgroundColor: '#101827',
  },

  container: {
    flexGrow: 1,
    padding: 22,
    paddingBottom: 36,
  },

  eyebrow: {
    color: '#61D6B2',
    fontSize: 11,
    fontWeight: '800',
    letterSpacing: 1.5,
    marginTop: 12,
  },

  title: {
    color: '#FFFFFF',
    fontSize: 30,
    fontWeight: '800',
    marginTop: 8,
  },

  subtitle: {
    color: '#AAB5C5',
    fontSize: 14,
    lineHeight: 21,
    marginTop: 7,
    marginBottom: 22,
  },

  balanceCard: {
    backgroundColor: '#1D2B40',
    borderRadius: 18,
    padding: 22,
    marginBottom: 18,
  },

  balanceLabel: {
    color: '#B9C5D5',
    fontSize: 13,
  },

  balanceValue: {
    color: '#61D6B2',
    fontSize: 30,
    fontWeight: '800',
    marginTop: 10,
  },

  balanceFoot: {
    color: '#B9C5D5',
    fontSize: 12,
    marginTop: 8,
  },

  primaryButton: {
    backgroundColor: '#25B88A',
    padding: 16,
    borderRadius: 13,
    alignItems: 'center',
    marginBottom: 25,
  },

  primaryButtonText: {
    color: '#071B18',
    fontSize: 15,
    fontWeight: '800',
  },

  sectionHeader: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
    marginBottom: 12,
  },

  sectionTitle: {
    color: '#FFFFFF',
    fontSize: 18,
    fontWeight: '700',
  },

  counter: {
    color: '#9EACBF',
    fontSize: 12,
  },

  emptyBox: {
    borderWidth: 1,
    borderColor: '#34445B',
    borderRadius: 15,
    padding: 20,
    alignItems: 'center',
  },

  emptyTitle: {
    color: '#FFFFFF',
    fontWeight: '700',
    fontSize: 15,
  },

  emptyText: {
    color: '#AAB5C5',
    textAlign: 'center',
    lineHeight: 20,
    marginTop: 8,
  },

  expenseRow: {
    backgroundColor: '#1D2B40',
    borderRadius: 13,
    padding: 15,
    marginBottom: 10,
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
  },

  expenseInfo: {
    flex: 1,
    paddingRight: 10,
  },

  expenseName: {
    color: '#FFFFFF',
    fontSize: 14,
    fontWeight: '700',
  },

  expenseMeta: {
    color: '#AAB5C5',
    fontSize: 11,
    marginTop: 6,
  },

  expenseRight: {
    alignItems: 'flex-end',
  },

  expenseAmount: {
    color: '#61D6B2',
    fontWeight: '800',
    fontSize: 14,
  },

  deleteText: {
    color: '#FF8F8F',
    fontSize: 11,
    marginTop: 7,
  },

  footer: {
    color: '#7F8DA2',
    fontSize: 11,
    textAlign: 'center',
    lineHeight: 17,
    marginTop: 22,
  },

  backText: {
    color: '#61D6B2',
    fontSize: 15,
    fontWeight: '700',
    marginBottom: 16,
  },

  formCard: {
    backgroundColor: '#1D2B40',
    borderRadius: 18,
    padding: 18,
  },

  label: {
    color: '#EAF0F7',
    fontSize: 13,
    fontWeight: '700',
    marginBottom: 8,
    marginTop: 12,
  },

  input: {
    backgroundColor: '#101827',
    color: '#FFFFFF',
    borderWidth: 1,
    borderColor: '#3B4B62',
    borderRadius: 11,
    paddingHorizontal: 13,
    paddingVertical: 13,
    fontSize: 14,
  },

  categoryWrap: {
    flexDirection: 'row',
    flexWrap: 'wrap',
    marginTop: 3,
    marginBottom: 20,
  },

  categoryChip: {
    borderWidth: 1,
    borderColor: '#52627A',
    paddingVertical: 9,
    paddingHorizontal: 12,
    borderRadius: 20,
    marginRight: 7,
    marginBottom: 8,
  },

  categoryChipActive: {
    backgroundColor: '#25B88A',
    borderColor: '#25B88A',
  },

  categoryText: {
    color: '#D5DEEA',
    fontSize: 12,
  },

  categoryTextActive: {
    color: '#071B18',
    fontWeight: '800',
  },
});
