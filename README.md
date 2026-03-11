# Controller

```
package br.edu.ifsc.controller;
import br.edu.ifsc.model.Funcionario;
import java.net.URL;
import java.util.ResourceBundle;
import javafx.event.ActionEvent;
import javafx.fxml.FXML;
import javafx.fxml.Initializable;
import javafx.scene.control.Alert;
import javafx.scene.control.Button;
import javafx.scene.control.Spinner;
import javafx.scene.control.SpinnerValueFactory;
import javafx.scene.control.TextField;
import javafx.stage.Stage;
import br.edu.ifsc.utils.Utils;

// Classe controladora da tela FXML
// Implementa Initializable para executar código ao iniciar a interface
public class FXMLCalculoSalarioController implements Initializable {

    // Liga o campo TextField do FXML com esta variável
    @FXML
    private TextField tfNome;

    // Liga o botão calcular do FXML
    @FXML
    private Button btCalcular;

    // Liga o botão novo do FXML
    @FXML
    private Button btNovo;

    // Spinner para selecionar quantidade de dependentes
    @FXML
    private Spinner<Integer> spDependentes;

    // Campo de texto para matrícula
    @FXML
    private TextField tfMatricula;

    // Campo de texto para salário base
    @FXML
    private TextField tfSalario;


    // Método executado automaticamente quando a tela é carregada
    @Override
    public void initialize(URL url, ResourceBundle rb) {

        // Cria um controlador de valores para o Spinner
        // mínimo = 0 dependentes
        // máximo = 20 dependentes
        // valor inicial = 0
        SpinnerValueFactory<Integer> valueFactory =
                new SpinnerValueFactory.IntegerSpinnerValueFactory(0, 20, 0);

        // Define essa configuração para o Spinner
        spDependentes.setValueFactory(valueFactory);
    }

    // Método chamado quando o botão CALCULAR é clicado
    @FXML
    private void handleBtCalcular(ActionEvent event) {

        // Converte o texto da matrícula para número inteiro
        int matricula = Integer.parseInt(tfMatricula.getText());

        // Obtém o nome digitado no campo de texto
        String nome = tfNome.getText();

        // Obtém o valor selecionado no Spinner de dependentes
        Integer dependentes = spDependentes.getValue();

        // Converte o salário digitado para número decimal
        float salarioBase = Float.parseFloat(tfSalario.getText());

        // Cria um objeto Funcionario com os dados informados
        Funcionario f = new Funcionario(matricula, nome, salarioBase, dependentes);

        // Chama método para mostrar o resultado
        apresentarResultado(f);
    }

    // Método chamado quando o botão NOVO é clicado
    @FXML
    private void handleBtNovo(ActionEvent event) {

        // Limpa o campo nome
        tfNome.setText(null);

        // Limpa o campo matrícula
        tfMatricula.setText(null);

        // Limpa o campo salário
        tfSalario.setText(null);

        // Define o valor do Spinner de dependentes para 0
        spDependentes.getValueFactory().setValue(0);

        // Coloca o cursor novamente no campo matrícula
        tfMatricula.requestFocus();
    }

    // Método responsável por mostrar o resultado do cálculo
    private void apresentarResultado(Funcionario funcionario) {

        // Cria uma caixa de diálogo do tipo informação
        Alert dlgResultado = new Alert(Alert.AlertType.INFORMATION);

        // Define o título da janela
        dlgResultado.setTitle("Salário Calculado...");

        // Obtém a janela (Stage) da caixa de diálogo
        Stage dialogStage = (Stage) dlgResultado.getDialogPane().getScene().getWindow();

        // Define o ícone da aplicação na janela
        dialogStage.getIcons().add(Utils.APPLICATION_ICON);

        // Define o texto do cabeçalho do diálogo
        dlgResultado.setHeaderText(" Resumo do Salário do(a) " + funcionario.getNome());

        // Aplica um arquivo CSS ao diálogo
        dlgResultado.getDialogPane().getStylesheets().add(
                getClass().getResource("/css/dialog_css.css").toExternalForm());

        // Adiciona uma classe de estilo CSS ao diálogo
        dlgResultado.getDialogPane().getStyleClass().add("myDialog");

        // Define o conteúdo do alerta com os dados do funcionário
        dlgResultado.setContentText(funcionario.getDados());

        // Mostra o alerta e espera o usuário fechar
        dlgResultado.showAndWait();
    }

}

```
